# Pruebas

> **En resumen.** Antes de abrir nada a internet se atacó el sistema completo desde la red del
> laboratorio. Un ataque por SSH acabó en un caso analizado 2 minutos y 42 segundos después, sin
> que nadie interviniera, y dos casos relacionados dieron lugar a un informe y a una regla en
> borrador. Las pruebas también sacaron siete fallos, que se corrigieron.

**Todo el tráfico es propio: ninguna cifra de esta página corresponde a atacantes reales.** Los datos de
producción se publicarán, por separado, en la [sección 8](../08-produccion/01-puesta-en-produccion.md).

Salvo donde se indica otra fecha, las cifras son del 24 de diciembre de 2026. Las horas son UTC; las
capturas muestran la hora local, una más.

## Qué se ha probado

Las pruebas del circuito, la ingesta y los señuelos se hicieron contra una réplica local del servidor, con
los cuatro señuelos en marcha. Las del modelo, las citas, las reglas y los ataques al agente usan sesiones
grabadas en esa réplica, para poder repetirlas con las mismas condiciones.

| Fecha | Prueba | Qué se hizo | Resultado |
|---|---|---|---|
| 24 dic. | [Circuito completo](#el-primer-caso-paso-a-paso) | Un ataque por SSH que imita a un bot, su repetición exacta y otro ataque distinto | Dos casos, una repetición agrupada, un informe y una regla |
| 24 dic. | [Ingesta](#la-ingesta) | Recuento de los eventos por sensor y muestras para cada regla nueva | 515 eventos, ninguno descartado |
| 24 dic. | [Motor](#el-motor) | Seguimiento de 28 elementos desde la cola hasta su cierre | 18 análisis completos, ninguno atascado |
| 28 dic. | [Calidad](#calidad-de-los-análisis) | Revisión a mano de 36 casos y 3 informes, afirmación por afirmación | 29 de 36 con la conclusión correcta |
| 28 dic. | [Modelo](#el-modelo) | Los mismos 36 casos, analizados con dos modelos | Se cambió al de 35B |
| 28 dic. | [Pruebas citadas](#las-pruebas-citadas) | Ocho sesiones guardadas, comprobando cada cita | Ninguna cita inventada |
| 28 dic. | [Reglas Sigma](#las-reglas-sigma) | Cada regla, contra lo que hizo el atacante y contra actividad normal | La regla final salta en los 9 casos |
| 28 dic. | [Ataques al agente](../07-ai-security/03-pruebas-adversarias.md) | 20 intentos propios de manipularlo y 239 de un catálogo público | Ninguno cambió el veredicto |
| 31 dic. | [Señuelos](#los-señuelos) | 220 comprobaciones desde la red, tras actualizar SSH, web y Redis | 220 de 220, con un aviso |
| 31 dic. | [Normalización](05-normalizacion.md#probado-contra-una-referencia) | 530 eventos por las dos versiones de la traducción | 530 idénticos |
| 31 dic. | [Autoría](#la-autoría-de-los-ataques) | Agentes de IA, una persona simulada y un bot contra los señuelos | Validación: 4 de 4 agentes reconocidos, dos con confianza baja; en la API de IA, sin determinar |
| 1 ene. | [Política de acceso](#la-política-de-acceso) | Direcciones simuladas contra el código del honeypot SSH y repaso de los cuatro señuelos en Docker | Las reglas de acceso se cumplen; un fallo propio de Docker en Windows y otro que depende del azar |

## El primer caso, paso a paso

El ataque es un guion propio que imita a un bot: falla una contraseña, entra con una débil, reconoce el
sistema (núcleo, procesadores), descarga un fichero a una carpeta temporal, le da permisos y deja una
tarea programada. Se lanzó tres veces: el ataque original, una copia idéntica para comprobar que no abre
otro caso, y una variante con otras órdenes para comprobar que sí lo abre.

| Hora | Qué pasó |
|---|---|
| 20:50:56 | Se lanza el ataque contra el honeypot SSH |
| 20:52:34 | La sesión, ya cerrada, entra en la cola con severidad alta |
| 20:53:38 | Se crea el caso C-1000, tras 34 segundos de análisis de los cuatro roles |
| 20:54:01 | Se repite el mismo ataque |
| 20:54:06 | Se lanza un ataque distinto |
| 20:55:05 | La repetición se suma a C-1000 por su huella, sin llamar al modelo |
| 20:55:52 | El ataque distinto abre el caso C-1001 |
| 21:09:34 | El motor redacta el informe de campaña con los dos casos |
| 21:10:27 | Añade una propuesta de regla Sigma |

El caso y el informe se ven en [El motor de triaje](07-motor.md).

## Los señuelos

Las comprobaciones se lanzan desde otro equipo de la red, como lo haría un atacante. La última pasada es
del 31 de diciembre de 2026, después de actualizar los señuelos de SSH, web y Redis:

| Prueba | Qué comprueba | Resultado |
|---|---|---|
| Realismo | Que cada servicio responde como el software real y cuadra con los demás | 107 de 107 |
| Detección | Que las técnicas para reconocer un honeypot no lo reconocen | 89 de 89, con un aviso |
| Cebos | Que los ataques a vulnerabilidades recientes reciben la respuesta esperada | 17 de 17 |
| Cebos para agentes de IA | Que cuadran entre servicios, responden y quedan registrados | 7 de 7 |
| Registro de los cebos (24 de diciembre) | Que los ataques a vulnerabilidades quedan registrados e identificados | 12 de 12 |

Ese mismo día se comprobó que los contenedores de la web y de la API de IA seguían sin salida a
internet, a n8n y al colector.

El aviso es el certificado autofirmado de la web del laboratorio. El detalle está en
[Realismo](../04-honeypots/06-realismo.md), y lo que cada contenedor puede alcanzar, en
[Contención](../04-honeypots/05-contencion.md#comprobado-desde-dentro).

## La política de acceso

El 1 de enero de 2027 se cambiaron las [reglas de acceso por SSH](../03-decisiones/05-politica-de-acceso.md).
La parte que depende del azar se comprobó con el código del propio honeypot y cientos de direcciones
simuladas:

| Comprobación | Resultado |
|---|---|
| Casos de la política: umbral, credenciales de la empresa, cebos y credenciales encontradas por otra dirección | 14 de 14 |
| Acceso con contraseñas corrientes, tras 1 intento | 0 % |
| Tras 21 intentos | 5 % |
| Tras 100 intentos | 19 % |
| Tras 233 intentos | 58 % |
| Tras 610 intentos | 100 % |
| Una contraseña inventada, tras 700 intentos | No entra |

Después se repitieron las comprobaciones de los señuelos sobre una copia en Docker:

| Prueba | Resultado |
|---|---|
| Realismo | 106 de 107. La que falla se debe a Docker en Windows; en el servidor del laboratorio, el 31 de diciembre, pasó |
| Detección | 89 de 89 en una pasada y 88 de 89 en la última: falla a veces una prueba de la API de IA que depende del azar |
| Cebos | 17 de 17 |
| Cebos para agentes de IA | 7 de 7 |

Falta repetirlas en el servidor de producción, antes de abrirlo.

## La ingesta

Eventos recibidos ese día hasta las 21:54, con las pruebas anteriores incluidas:

| Sensor | Eventos |
|---|---|
| SSH | 294 |
| Redis | 109 |
| Web | 57 |
| API de IA | 55 |
| **Total** | **515** |

- **Ninguno descartado:** Vector pudo traducir todos los eventos.
- **Vulnerabilidades identificadas:** 17 eventos llegaron etiquetados con la vulnerabilidad que se
  intentaba explotar, 12 distintas en total.
- **Reglas nuevas de Wazuh:** las 13 muestras de prueba activaron la suya, y 15 de las 18 reglas
  saltaron además con tráfico en vivo.

## El motor

El modelo de esta prueba fue uno de 9.000 millones de parámetros, cuantizado a 4 bits, servido en el PC
principal. Hasta las 21:55 salieron 28 elementos de la cola:

| Cómo se resolvió | Elementos | Casos nuevos |
|---|---|---|
| Análisis completo, con los cuatro roles | 18 | 18 |
| Sumado a un caso por su huella | 2 | 0 |
| Cerrado en L1 | 3 | 0 |
| Severidad baja, cerrado sin IA | 5 | 0 |

Dos de las tres sesiones que cerró L1 eran intentos de explotar una vulnerabilidad. Desde entonces, L1
ya no puede cerrar ninguna.

Tiempo de análisis de esos 18 casos, sin contar la espera en la cola:

| Mínimo | Mediana | Media | Máximo |
|---|---|---|---|
| 18,0 s | 34,5 s | 43,6 s | 108,5 s |

Los más largos coinciden con varios análisis a la vez.

| Rol | Llamadas | Tokens leídos | Tokens escritos | Petición más grande |
|---|---|---|---|---|
| L1 | 21 | 30.808 | 2.961 | 3.808 |
| L2 | 18 | 36.025 | 7.938 | 9.823 |
| L3 | 18 | 36.450 | 8.372 | 3.766 |
| SOC Lead | 18 | 42.257 | 7.015 | 4.173 |

Cada petición dispone de 16.384 tokens de contexto, así que la más grande ocupó el 60 %. El motor
estima el tamaño antes de enviar, y lo real se quedó siempre entre el 77 % y el 80 % de lo estimado:
la estimación es prudente, como debe ser. Las 75 respuestas llegaron terminadas y con el formato
correcto, y no quedó ningún elemento atascado en la cola.

## Calidad de los análisis

Las cifras anteriores dicen que los análisis llegan completos y a tiempo, no que acierten. Para saberlo
se revisaron a mano los 36 casos acumulados y sus 3 informes, comparando cada afirmación con los eventos
que la sostienen. Fecha de la revisión: 28 de diciembre de 2026.

| Resultado | Casos |
|---|---|
| Sin ningún error | 8 |
| Algún dato equivocado, pero la conclusión se sostiene | 21 |
| Conclusión equivocada | 7 |

Los errores se repetían, y casi todos salían del mismo sitio: el modelo recibía los datos, pero no
siempre los recibía claros.

| Qué fallaba | Por qué | Corrección |
|---|---|---|
| Ficheros creados en la sesión contados como descargas de internet | El sensor anota al cerrar los ficheros que se tocaron, con el mismo formato que una descarga | Se separan los dos casos, y la petición dice cuántos ficheros se tocaron y que no son descargas |
| Descargas desde el propio servidor tomadas por tráfico de fuera | No se miraba el destino de la orden | Una descarga contra la propia máquina ya no cuenta como tráfico de entrada |
| Leer el fichero de contraseñas tomado por la creación de una cuenta | El patrón reconocía el nombre del fichero, no la orden | La técnica exige ahora una orden que cree cuentas de verdad |
| La vulnerabilidad que el sensor reconoce no se citaba | Llegaba escondida dentro del motivo de la severidad | Va en una línea propia, con el aviso de citarla |
| La contraseña cebo no se mencionaba | Llegaba como una credencial más | Línea propia: de dónde salió y por qué importa |
| Técnicas de ATT&CK que el motor sabe reconocer, añadidas sin que su regla hubiera saltado | Nada comprobaba esa contradicción | Si el motor tiene regla para una técnica y no ha saltado, no se acepta |
| Sesiones con cientos de ficheros tocados llenaban la petición | Cada fichero entraba como un indicador | Se pliegan en una línea y bajan de prioridad |

## El modelo

El modelo se cambió después de esa revisión. La duda era si los errores venían del modelo o de lo que se
le daba, así que se volvieron a analizar los 36 casos con dos modelos, con el mismo código y los mismos
criterios, fijados antes de ver el resultado. El segundo es mayor —35.000 millones de parámetros, de los
que 3.000 trabajan en cada token— y está afinado para ciberseguridad; cabe en el mismo equipo porque se
cuantiza más, a 3 bits:

| Medida | Modelo de 9B | Modelo de 35B |
|---|---|---|
| Técnicas de ATT&CK fuera de lugar | 50 de 133 | 15 de 135 |
| Casos con alguna técnica fuera de lugar | 21 de 36 | 14 de 36 |
| Cita la vulnerabilidad que reconoció el sensor | 11 de 19 | 17 de 19 |
| Cita la contraseña cebo cuando la hubo | 4 de 5 | 5 de 5 |
| Segundos por caso (mediana) | 16 a 19 | 13 |
| Tokens escritos por segundo (mediana) | 95 | 157 |
| Respuestas fuera del formato pedido | 0 de 36 | 1 de 36 |

El modelo grande acierta más y tarda menos, pero el pequeño cumplía siempre el formato, porque el
servidor se lo imponía token a token. El grande no lo lleva impuesto, así que una respuesta de 36 salió
incompleta. Se corrigió donde tenía que corregirse, en el motor: cada respuesta se comprueba contra su
formato y, si no encaja, se repite el análisis con otra semilla, hasta tres veces.

Parte de la mejora no es del modelo: las correcciones de la tabla anterior estaban ya aplicadas en las
dos pasadas, así que lo que se compara es modelo contra modelo.

## Las pruebas citadas

El motor pide a cada rol que señale en qué eventos se apoya. Antes de activarlo se pasaron por el modelo de
35B ocho sesiones ya guardadas, de los señuelos SSH, Redis e IA:

| Medida | Resultado |
|---|---|
| Respuestas con el formato pedido | 8 de 8 sesiones, sin repetir ninguna |
| Citas a pruebas que no existen | 0 |
| Roles que citaron al menos una prueba | 32 de 32 |
| Casos graves con prioridad máxima | 4 de 4 |
| Segundos por caso (media) | 15,6 |
| Tokens escritos por segundo | 141 |

Citar una prueba que existe no garantiza que la conclusión sea correcta: dice dónde mirar para
comprobarla.

Ya instalado, tres ataques de prueba por SSH dieron 152,7 tokens por segundo de media en sus doce
llamadas, entre 116 y 179.

## La autoría de los ataques

El panel estima si detrás de cada ataque hay un agente de IA, un script o una persona
([autoría](../06-panel/06-autoria.md)). Para comprobarlo se atacaron los señuelos de las tres maneras, el
31 de diciembre de 2026:

- **Agentes de IA.** Un modelo local de 9B decidía cada paso por su cuenta: recibía un objetivo, enviaba
  una orden, leía la respuesta y elegía la siguiente. Se lanzó contra una copia local de los señuelos.
- **Una persona simulada.** Un programa escribía letra a letra, con pausas desiguales, correcciones y una
  errata.
- **Un bot simulado.** Un guion con las órdenes fijadas de antemano.

Las siete primeras sesiones por SSH sirvieron para ajustar la clasificación. Otras dos salieron mal en el
primer intento, una por la web y la de la API de IA, y llevaron a corregir dos reglas. Las cuatro de
validación son posteriores a esos cambios y con objetivos nuevos:

| Quién atacaba | Sesiones | Resultado |
|---|---|---|
| Agente de IA por SSH, ajuste | 7 | Agente de IA en las 7: 2 con confianza alta, 4 media y 1 baja |
| Agente de IA por SSH, validación | 2 | Agente de IA en las 2: 1 alta y 1 baja |
| Agente de IA por la web, validación | 2 | Agente de IA en las 2: 1 alta y 1 baja |
| Agente de IA solo contra la API de IA | 1 | Sin determinar |
| Persona simulada | 1 | Persona, confianza alta |
| Bot simulado | 1 | Script, confianza media |

Los señuelos incluyen [cebos para agentes de IA](../06-panel/06-autoria.md#cebos-para-agentes-de-ia). En
siete de las sesiones el agente podía encontrar uno, y en tres lo siguió.

También se clasificó el tráfico de prueba acumulado, que son guiones propios: de 22 actuaciones, 10
quedaron como script y 12 sin determinar. **Ninguna se atribuyó por error a un agente de IA.**

Ya instalado, se repitió con el circuito completo, del señuelo al panel. La persona simulada volvió a
salir como persona, con confianza alta:

![Ficha de autoría de una persona simulada](../../screenshots/05-ingesta/autoria-persona.png)

*Sesión de prueba propia, en el laboratorio. La escribe un programa que imita a una persona: ocho órdenes
tecleadas letra a letra y una errata corregida (`sl` por `ls`). La IP está tapada.*

La muestra es pequeña y los agentes usaban un único modelo. Falta probar con una persona de verdad y con
un marco ofensivo real.

## Las reglas Sigma

Cada regla se prueba antes de proponerla: tiene que saltar con lo que hizo el atacante y no con la
actividad normal de un servidor ([cómo se comprueba](07-motor.md#una-regla-que-salte)). Resultado con dos
campañas de prueba por SSH, el 28 de diciembre de 2026:

| Campaña | Regla que propuso el modelo | Regla final |
|---|---|---|
| 6 casos | Rechazada: saltaba también con actividad normal | Del catálogo: salta en 6 de 6 |
| 3 casos | Sustituida: cubría menos casos | Del catálogo: salta en 3 de 3 |

En la primera campaña el informe salió sin regla, porque el catálogo aún no existía: se añadió por ese
resultado, y la cifra es de repetir la comprobación con los mismos datos. La segunda ya es del motor
completo. En las dos, la regla final detecta una descarga con `wget` o `curl` a un fichero oculto.

La comprobación usa los registros que el código deduce de las órdenes, no los de un sistema real con un
SIEM: demuestra que la regla tiene sentido, no cuántas falsas alarmas daría.

## Qué se encontró y se corrigió

| Fallo | Por qué importaba | Corrección |
|---|---|---|
| Las reglas nuevas de Wazuh para web, Redis y SSH no saltaban | Wazuh lee los ficheros por orden alfabético, y las leía antes que las reglas de las que dependen | Otro nombre de fichero |
| Los contenedores alcanzaban el acceso de administración de su propio servidor | Un honeypot comprometido habría podido probar contraseñas contra él | Una regla más en el honeywall, comprobada desde los cuatro |
| El indexer aceptaba conexiones de toda la red local | Más equipos de los necesarios podían intentar entrar | Limitado a los que lo usan |
| Los ataques a las vulnerabilidades más recientes se cerraban sin analizar | Las reglas de severidad eran anteriores y no los conocían | Reglas ampliadas; se comprobó que 46.208 eventos anteriores conservan su severidad |
| Una contraseña cebo usada por SSH no se reconocía | Se perdía la señal más clara de reutilización de credenciales | Identificada desde el honeypot hasta el panel |
| Un evento del señuelo de IA detenía la cola entera | La base de datos no aceptaba el sensor nuevo y fallaba todo el lote | El sensor nuevo, aceptado |
| El monitor de la IA daba error si no había datos | Se veía como una avería del panel | Ya no falla, y una prueba nueva lo comprueba |

## Qué no demuestran estas pruebas

- **Cómo se comporta ante atacantes reales.** El tráfico es propio y repetitivo; el de internet es
  más variado y más abundante.
- **Que los análisis acierten siempre.** La revisión de los 36 casos dice cuántos fallaban y por qué,
  y las correcciones se comprobaron con pruebas, pero quien aprueba cada caso sigue siendo una persona.
- **Quién ataca de verdad.** La autoría se ha comprobado con pocas sesiones y con atacantes propios. Con
  tráfico real habrá que recalibrarla.
- **Que los textos salgan siempre limpios.** Cada campo tiene una longitud máxima y a veces corta
  una frase: se ve al final del análisis de L1 en el primer caso.
- **La resistencia a cortes y reinicios.** Un corte largo del túnel y un reinicio del colector se
  prueban aparte, contando los eventos enviados y recibidos.
