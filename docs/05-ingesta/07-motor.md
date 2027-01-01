# El motor de triaje

> **En resumen.** El motor saca una sesión de la cola y la convierte en un caso que una persona
> puede revisar. Cuatro roles de un modelo local la analizan en orden, como en un SOC. El código
> decide lo que no puede fallar: la severidad, qué técnicas son válidas y qué no se puede
> descartar. Todo corre en casa: ningún dato sale a un servicio de IA externo.

![El motor de triaje por dentro](motor.svg)

El motor se documenta por lo que hace. Los prompts, los esquemas y la configuración no se publican
([por qué](../03-decisiones/06-motor-privado.md)).

## Antes de llamar al modelo

| Paso | Qué hace el código |
|---|---|
| Severidad | Llega fijada desde la [cola](06-cola.md), con reglas |
| Indicadores | Extrae IPs, URLs y hashes con patrones; nunca los da el modelo |
| Técnicas iniciales | Reconoce las órdenes más habituales y propone su técnica de ATT&CK. Los ataques a una IA los clasifica con ATLAS |
| Pruebas | Numera las líneas más relevantes de la sesión (E1, E2…) para que cada rol pueda citarlas |
| Huella | Resume la receta de la sesión sin los datos que cambian, como IPs, números o direcciones de descarga |
| Recorte | Si la sesión no cabe en el contexto, pliega repeticiones y deja primero lo más relevante |

La huella evita analizar dos veces lo mismo. Un bot repite su receta una y otra vez; si ya hay un
caso sin revisar con esa huella, la sesión se suma a él sin llamar al modelo. Hay una excepción: si
trae un binario o un servidor que ese caso no tiene, se analiza aparte, aunque las órdenes sean las
mismas. En el señuelo de IA, un prompt que intenta manipular también forma parte de la receta: si cambia,
se analiza aparte.

## Los cuatro roles

| Rol | Qué recibe | Qué aporta |
|---|---|---|
| L1 · Triaje | Un resumen de la sesión y sus eventos en versión corta | Qué ha pasado, si parece automático y si merece seguir |
| L2 · Análisis | El triaje y la sesión con todo el detalle que cabe | Técnica, objetivo, herramientas y ofuscación |
| L3 · Correlación | Los dos análisis, el historial de esas IPs e indicadores y los casos parecidos | Perfil, sofisticación y relación con una campaña |
| SOC Lead | Los tres análisis y los eventos más relevantes | El veredicto propuesto: título, resumen, severidad y prioridad |

Cada rol señala las pruebas en las que se apoya. L3 no lee la sesión en bruto: ve las líneas que han
citado los dos anteriores. Su historial no cuenta la sesión que se analiza, para no tomar por
reincidente a quien llega por primera vez. El SOC Lead vuelve a
ver los eventos más relevantes para no decidir solo por lo que otros dicen.

![Análisis de un caso por los distintos roles](../../screenshots/05-ingesta/caso-primer-ataque.png)

*El primer caso del motor, con tráfico de prueba propio en el laboratorio. La contraseña, la IP y el
dominio están tapados.*

## Qué decide el modelo y qué decide el código

| Decisión | Quién | Regla |
|---|---|---|
| Describir la técnica y el objetivo | Modelo | Es su trabajo |
| Severidad | Código | El modelo puede subirla, nunca bajarla |
| Técnicas de ATT&CK | Código | Las que no existen en el catálogo se descartan |
| Técnicas de ATLAS | Código | Las asignan reglas; el modelo no las propone |
| Pruebas citadas | Los dos | El modelo elige la referencia y el código pone el evento. Una cita que no existe se conserva y se marca |
| Prioridad | Los dos | La propone el modelo. Lo grave, los cebos usados y la manipulación siempre requieren analista |
| Casos relacionados | Código | Solo valen los que se le enseñaron al modelo |
| Cerrar una sesión en L1 | Nadie | L1 puede proponerlo, pero no se aplica: en las primeras pruebas de laboratorio cerró tres sesiones y dos eran intentos de explotar una vulnerabilidad |
| IPs, URLs y hashes en el texto | Código | Los que no estén en la evidencia se sustituyen por «no verificado» |
| Herramientas y ficheros del atacante | Código | Solo quedan los que aparecen en la sesión |
| Regla Sigma | Los dos | El modelo elige las condiciones; el código la escribe y la prueba. Si no salta con las órdenes del atacante, o salta con las de un servidor normal, se descarta |
| Aviso de manipulación | Los dos | Basta con que lo detecte uno: el caso empieza por ese aviso |
| Aprobar, editar o descartar | Una persona | Desde el panel ([revisión humana](../06-panel/03-revision-humana.md)) |

## El texto del atacante, tratado como tal

Lo que el motor analiza lo ha escrito quien ataca, y puede llevar instrucciones para el modelo. Por
eso:

- Los datos van envueltos en marcas aleatorias, distintas en cada sesión, y el modelo sabe que lo
  que hay dentro no son órdenes.
- Un detector busca frases típicas de manipulación antes de llamar al modelo.
- El mensaje de sistema lleva una señal secreta: si aparece en la respuesta, alguien ha conseguido
  que el modelo hable de más.
- El modelo no tiene herramientas. Aunque lo engañen, lo único que puede producir es un texto
  equivocado que después se comprueba y se revisa
  ([el modelo analiza, no actúa](../03-decisiones/03-ia-recomienda.md)).

## Del caso al informe

Cuando varios casos comparten huella o un indicador que no sea la IP, forman una campaña. También lo
es un solo caso con muchas sesiones o muchas IPs, porque la huella junta ahí a los bots que se repiten.
El motor redacta entonces un informe y, si procede, una regla Sigma. Los datos (fechas, casos,
indicadores, técnicas) los escribe el código; el modelo solo redacta el análisis. En la regla, el modelo
elige las condiciones y el código escribe el YAML, solo con valores vistos en la evidencia.

### Una regla que salte

Las primeras reglas eran correctas en la forma e inútiles en la práctica: pedían `wget`, `chmod` y
`crontab` a la vez, y en Linux cada orden es un proceso distinto, así que ningún registro las cumple
juntas. Ahora el código traduce la sesión a los registros que dejaría en un sistema real (procesos,
ficheros, conexiones, peticiones web u órdenes de Redis) y prueba la regla dos veces:

1. **Contra lo que hizo el atacante.** Tiene que saltar con al menos un registro.
2. **Contra una lista de actividad normal**, como actualizar paquetes, ver las tareas programadas o
   entrar en WordPress. No puede saltar con ninguno.

Si la regla del modelo no pasa, o cubre menos casos que otra, el código usa una de un catálogo corto de
comportamientos conocidos: una descarga a un fichero oculto, tareas programadas cargadas desde la entrada
estándar, una clave SSH añadida, un programa oculto en una carpeta temporal o un Redis dirigido a esos
ficheros. Pasa las mismas dos pruebas. Si ninguna sirve, el informe sale sin regla y queda anotado el
motivo.

Las etiquetas de ATT&CK salen de la orden que hace saltar la regla, no de lo que diga el texto, y la regla
dice con cuántos casos de la campaña salta. Sigue siendo un borrador: la lista de actividad normal es
corta y no sustituye a probarla en un sistema propio.

![Informe de campaña en borrador](../../screenshots/05-ingesta/informe-borrador.png)

*Informe generado a partir de los dos primeros casos, con tráfico de prueba propio. Nace como borrador y
no avanza sin una persona. La contraseña está tapada.*

Las IPs no unen casos: los bots las cambian a menudo, y dos atacantes distintos pueden compartir una.
Tampoco unen los indicadores que usa todo el mundo, como una web que devuelve la IP pública o el hash
de un fichero vacío.

## Si el PC del modelo está apagado

La cola espera. Los eventos se siguen recibiendo, normalizando y viendo en el panel; lo que se
retrasa es el análisis. Al volver el modelo, el motor empieza por lo más grave.

El rendimiento, medido con ataques de prueba, está en [Pruebas](08-pruebas.md).
