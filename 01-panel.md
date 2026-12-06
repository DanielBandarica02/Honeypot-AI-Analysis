# Panel

> **En resumen.** El panel es la consola del proyecto. En una pantalla se ve qué está pasando en
> los tres señuelos, qué casos ha abierto el motor de triaje y qué informes esperan revisión.
> Responde a las preguntas de inteligencia con datos, no con impresiones, y es el único sitio
> desde el que una persona aprueba lo que el motor propone.

![Resumen del panel](../../screenshots/06-panel/resumen.png)

*Todas las capturas usan datos de ejemplo con el mismo formato que los reales: direcciones IP
reservadas para documentación y dominios que no existen.*

## Qué muestra cada vista

| Vista | Qué se ve | Pregunta que ayuda a responder |
|---|---|---|
| Resumen | Eventos, IPs únicas, accesos por SSH, descargas y casos por revisar; actividad por hora y sensor; IPs, credenciales y comandos más frecuentes | Visión general del periodo |
| Honeypots · SSH | Cada acceso con usuario, contraseña, comandos y descargas; ficheros descargados con su hash | PIR-1: qué hacen los bots tras entrar |
| Honeypots · Web | Lo que intentan contra WordPress, agrupado por etiqueta; credenciales probadas | PIR-2: explotación web · PIR-3: credenciales |
| Honeypots · Redis | Cadenas de ataque paso a paso: cambio de directorio, volcado, réplica remota | PIR-4: campañas de minería |
| Casos | Los casos del motor con el veredicto de cada rol, para aprobar o descartar | Supervisión del triaje |
| Indicadores | IPs, URLs, hashes e IP:puerto extraídos de los casos, con primera y última aparición | Indicadores listos para bloquear o compartir |
| Informes | Borradores, revisión, aprobación y publicación | El producto final |

El periodo (última hora, 24 horas o 7 días) se cambia en cada vista. La barra lateral indica si
cada sensor está enviando datos.

![Cadenas de ataque contra Redis](../../screenshots/06-panel/honeypots-redis.png)

## De dónde salen los datos

Los tres honeypots registran en formatos distintos. Antes de llegar al panel, cada evento se
traduce a un **esquema común**: los mismos campos para el origen, la sesión, las credenciales o
el comando, venga del sensor que venga. El panel solo conoce ese esquema, así que no cambia
cuando cambia un honeypot.

Todo se guarda en OpenSearch, en cuatro grupos de índices:

| Índice | Contenido |
|---|---|
| Eventos | Un documento por evento, un índice por día |
| Casos | Lo que abre el motor de triaje, con el veredicto de cada rol |
| Indicadores | Los IOC extraídos, con su ciclo de vida |
| Informes | Cada informe con su estado y su texto |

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
