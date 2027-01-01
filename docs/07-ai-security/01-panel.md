# Panel

> **En resumen.** El panel es la consola del proyecto. En una pantalla se ve qué está pasando en
> los cuatro señuelos, qué casos ha abierto el motor de triaje, cómo se está comportando la IA y
> qué informes esperan revisión. Responde a las preguntas de inteligencia con datos, no con
> impresiones, y es el único sitio desde el que una persona aprueba lo que el motor propone.

![Resumen del panel](../../screenshots/06-panel/resumen.png)

*Las capturas de esta página usan datos de ejemplo, no ataques reales. Tienen el mismo formato que los
del sistema, con direcciones IP reservadas para documentación y dominios que no existen; el panel lo
indica en la barra superior.*

![Recorrido por el panel](../../screenshots/06-panel/panel-recorrido.gif)

## Qué muestra cada vista

| Vista | Qué se ve | Pregunta que ayuda a responder |
|---|---|---|
| Resumen | Eventos, IPs únicas, accesos por SSH y descargas; actividad por sensor; casos pendientes de revisión; reparto por autoría; IPs, credenciales y comandos más frecuentes; estado del motor | Visión general del periodo y qué espera una decisión |
| Honeypots · SSH | Primer intento, primera credencial válida y entrada, por separado; accesos por tipo de credencial; cada acceso con usuario, contraseña, comandos y descargas; ficheros descargados con su hash | PIR-1: qué hacen los bots tras entrar · PIR-3: credenciales |
| Honeypots · Web | Lo que intentan contra WordPress, agrupado por patrón detectado; credenciales probadas | PIR-2: explotación web · PIR-3: credenciales |
| Honeypots · Redis | Cadenas de ataque paso a paso: cambio de directorio, volcado, réplica remota | PIR-4: campañas de minería |
| Honeypots · IA | El señuelo de API de IA: modelos pedidos, rutas, intención de cada prompt y prompts más enviados | PIR-6: abuso de servidores de IA expuestos |
| Casos | Lista con búsqueda y filtros. Cada caso reúne el análisis de cada rol, sus pruebas, la autoría estimada, la cronología de la sesión y el historial sellado | Supervisión del triaje ([revisión humana](03-revision-humana.md)) |
| Autoría | Cada ataque, atribuido a un agente de IA, un script o una persona, con sus evidencias y su confianza | ¿Quién hay detrás? ([autoría](06-autoria.md)) |
| Indicadores | IPs, URLs, hashes e IP:puerto con reputación externa, filtros y exportación | Indicadores listos para bloquear o compartir |
| Informes | Borradores, revisión, aprobación y publicación, con la actividad observada en sus casos | El producto final |
| Monitor IA | Llamadas al modelo, latencia, velocidad, contexto, errores por rol y salvaguardas activadas | ¿La IA está sana y se comporta? ([monitor IA](05-monitor-ia.md)) |

El periodo (última hora, 24 horas o 7 días) se elige en Resumen, Honeypots, Autoría y Monitor IA. Desde la
barra superior se busca un caso, un informe o un indicador, y se ve si el motor está vivo; el menú
lateral indica cuándo envió datos cada sensor por última vez. Cada dirección IP enlaza con su
búsqueda en Indicadores, y desde ahí con sus casos.

El rojo, el ámbar y el verde se reservan para los estados y siempre van acompañados de texto, de
modo que la información no depende de distinguir el color.

![Accesos por SSH y tiempos hasta la entrada](../../screenshots/06-panel/honeypots-ssh.png)

*La espera añadida es el tiempo entre la primera credencial válida y la entrada: la pone el honeypot, no el
atacante ([política de acceso](../03-decisiones/05-politica-de-acceso.md#qué-queda-registrado)).*

![Cadenas de ataque contra Redis](../../screenshots/06-panel/honeypots-redis.png)

## Qué funciona ya en el laboratorio

El panel está completo y las capturas lo enseñan entero. Conectado a los honeypots del laboratorio, ya
muestra el tráfico de las pruebas: los eventos de los cuatro señuelos, los casos, la autoría, los
indicadores, los informes, el estado del motor y el [monitor IA](05-monitor-ia.md).

Falta una parte: la reputación de los indicadores. La consulta está hecha y probada con respuestas
simuladas, pero se activará con la exposición a internet: hasta entonces todo el tráfico es de la red
interna y no hay direcciones públicas por las que preguntar.

## El señuelo de IA

El cuarto sensor imita una API de modelos de lenguaje expuesta sin autenticación, como las que
se encuentran por miles en Internet. Responde a quien lista modelos, intenta descargarlos o le
manda prompts, y registra qué buscaba: inyección de prompt, robo de claves, jailbreak o
simplemente usar la GPU ajena.

![Pestaña IA de los honeypots](../../screenshots/06-panel/honeypots-ia.png)

El texto de los prompts lo escribe el atacante: el panel lo muestra tal cual, no lo ejecuta y no se lo
pasa a su asistente. Quien sí lo lee es el motor de triaje, como un dato más y con sus
[defensas](../07-ai-security/02-defensas.md).

## Indicadores: reputación y exportación

![Indicadores con reputación y exportación](../../screenshots/06-panel/indicadores.png)

Cada IP pública y cada hash se cruzan con fuentes externas de reputación y quedan clasificados como
**dirigido** (sin actividad masiva conocida), **ruido de Internet** (escáneres que tocan a todo
el mundo), **malicioso** (con detecciones) o **sin datos**. Es solo contexto para quien analiza:
**la reputación nunca cambia la severidad de un caso**, que la fijan reglas.

Fuera solo salen direcciones públicas y hashes. Las direcciones internas, las URL y los prompts no se
envían a nadie: una URL puede llevar datos dentro, y mandarla a analizar puede avisar a quien la controla.

La lista filtrada se exporta en tres formatos:

| Formato | Para qué |
|---|---|
| Lista `.txt` | Un valor por línea, para un cortafuegos o una lista de bloqueo |
| STIX 2.1 | Un bundle con un `indicator` por valor, con su patrón, fechas y confianza |
| MISP | Un evento con sus atributos, listo para importar |

## De dónde salen los datos

Los honeypots registran en formatos distintos. Antes de llegar al panel, cada evento se
traduce a un **esquema común**: los mismos campos para el origen, la sesión, las credenciales o
el comando, venga del sensor que venga. El panel solo conoce ese esquema, así que no cambia
cuando cambia un honeypot.

Todo se guarda en OpenSearch:

| Índice | Contenido |
|---|---|
| Eventos | Un documento por evento, un índice por día |
| Casos | Lo que abre el motor de triaje, con el análisis de cada rol, sus pruebas y su historial |
| Indicadores | Los IOC extraídos, con su ciclo de vida y su reputación |
| Informes | Cada informe con su estado, su texto y su historial |
| Estado del motor | Un único documento que el motor actualiza en cada ciclo |
| Telemetría de la IA | Cifras de cada llamada al modelo, de cada sesión triada y un latido cada minuto |

Los índices tienen un esquema estricto: un campo que no está previsto hace fallar la carga en vez
de colarse con un tipo adivinado. Cada documento tiene un identificador fijo, así que cargar dos
veces lo mismo no duplica nada.

## Cómo está hecho

| Capa | Herramientas |
|---|---|
| Datos | OpenSearch, la misma versión que usa el indexador de Wazuh |
| API | FastAPI |
| Web | React · Tailwind · ECharts |
| Despliegue | Docker Compose, contenedores sin privilegios y de solo lectura |

La API y la web se sirven desde un único contenedor. Como el resto del motor, su código no se
publica ([por qué](../03-decisiones/06-motor-privado.md)).

## Qué no hace

- **No admite consultas libres.** Solo existe un catálogo cerrado de consultas
  ([el asistente](02-asistente.md) también se limita a él).
- **No borra nada.** Ningún usuario del panel tiene permiso para borrar.
- **No está expuesto.** Solo escucha en el propio equipo ([seguridad](04-seguridad.md)).
- **No decide.** Muestra lo que propone el motor; cerrar un caso o publicar un informe es una
  decisión humana ([revisión humana](03-revision-humana.md)).
- **No responde automáticamente.** No bloquea atacantes: en un honeypot el objetivo es dejarles
  entrar y observar.
