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
| Técnicas iniciales | Reconoce las órdenes más habituales y propone su técnica de ATT&CK |
| Huella | Resume la receta de la sesión sin los datos que cambian, como IPs, números o direcciones de descarga |
| Recorte | Si la sesión no cabe en el contexto, pliega repeticiones y deja primero lo más relevante |

La huella evita analizar dos veces lo mismo. Un bot repite su receta una y otra vez; si ya hay un
caso sin revisar con esa huella, la sesión se suma a él sin llamar al modelo.

## Los cuatro roles

| Rol | Qué recibe | Qué aporta |
|---|---|---|
| L1 · Triaje | Un resumen de la sesión y sus eventos en versión corta | Qué ha pasado, si parece automático y si merece seguir |
| L2 · Análisis | El triaje y la sesión con todo el detalle que cabe | Técnica, objetivo, herramientas y ofuscación |
| L3 · Correlación | Los dos análisis, el historial de esas IPs e indicadores y los casos parecidos | Perfil, sofisticación y relación con una campaña |
| SOC Lead | Los tres análisis y los eventos más relevantes | El veredicto propuesto: título, resumen y severidad |

Cada rol ve solo lo que necesita para su parte. L3 no lee la sesión en bruto, y el SOC Lead vuelve a
ver los eventos más relevantes para no decidir solo por lo que otros dicen.

![Análisis de un caso por los distintos roles](../../screenshots/05-ingesta/caso-primer-ataque.png)

*El primer caso del motor, con tráfico de prueba propio. La contraseña, la IP y el dominio están
tapados.*

## Qué decide el modelo y qué decide el código

| Decisión | Quién | Regla |
|---|---|---|
| Describir la técnica y el objetivo | Modelo | Es su trabajo |
| Severidad | Código | El modelo puede subirla, nunca bajarla |
| Técnicas de ATT&CK | Código | Las que no existen en el catálogo se descartan |
| Casos relacionados | Código | Solo valen los que se le enseñaron al modelo |
| Cerrar una sesión en L1 | Los dos | L1 lo propone; el código solo lo acepta con severidad media, sin descargas, sin cebos y si L1 vio la sesión entera |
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

Cuando varios casos comparten huella o un indicador que no sea la IP, forman una campaña. El motor
redacta entonces un informe y, si procede, una regla Sigma. Los datos (fechas, casos, indicadores,
técnicas) los escribe el código; el modelo solo redacta el análisis.

![Informe de campaña en borrador](../../screenshots/05-ingesta/informe-borrador.png)

*Informe generado a partir de los dos primeros casos. Nace como borrador y no avanza sin una persona.
La contraseña está tapada.*

Las IPs no unen casos: los bots las cambian a menudo, y dos atacantes distintos pueden compartir una.

## Si el PC del modelo está apagado

La cola espera. Los eventos se siguen recibiendo, normalizando y viendo en el panel; lo que se
retrasa es el análisis. Al volver el modelo, el motor empieza por lo más grave.

El rendimiento medido está en [Pruebas](08-pruebas.md).
