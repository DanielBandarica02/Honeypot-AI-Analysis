# El servidor ficticio

> **En resumen.** Un señuelo no se delata por lo que le falta, sino por lo que no encaja. Por eso
> los cuatro honeypots se generan desde un único perfil de empresa: el mismo día de arranque, los
> mismos usuarios, la misma web por HTTP y en el disco. Así, lo que el atacante descubre en un
> servicio confirma lo que vio en otro.

![Recorrido por la web del señuelo](../../screenshots/04-honeypots/web-recorrido.gif)

*Las capturas de esta página son de la web del señuelo en el laboratorio. La empresa, sus clientes y su
contenido son ficticios.*

## La empresa

Una agencia de marketing y desarrollo web de Barcelona, con ocho personas, que aloja las webs de
sus clientes en su propio servidor ([por qué este perfil](../03-decisiones/02-perfil-unico.md)).
Ese servidor tiene justo lo que una agencia así dejaría expuesto por descuido: la web, el acceso
de administración, la caché y un modelo de IA que alguien instaló para probar un asistente.

La web es la cara visible del servidor y lo primero que mira una persona, así que tenía que parecer de
una empresa de verdad.

![Portada de la web](../../screenshots/04-honeypots/web-portada.png)

![Página de proyectos](../../screenshots/04-honeypots/web-proyectos.png)

![Una entrada del blog](../../screenshots/04-honeypots/web-entrada.png)

## Una sola historia en cuatro servicios

Lo que un atacante puede comprobar cruzando servicios, y que por tanto tiene que cuadrar:

| Lo que comprueba | Dónde lo ve | Dónde se confirma |
|---|---|---|
| Cuánto tiempo lleva encendido el servidor | `uptime` en la sesión SSH | La estadística de arranque de Redis |
| Qué versión de WordPress hay | Las cabeceras y el código de la web | `/var/www/html` desde la sesión SSH |
| Qué imágenes ha subido la agencia, y cuándo | El listado de `/wp-content/uploads/` en la web | El mismo directorio por SSH, con las mismas fechas |
| Quién escribe en el blog | La API pública de WordPress | Los usuarios del sistema y la caché de Redis |
| La contraseña de la base de datos | `wp-config.php`, leído por SSH | Sirve para entrar por SSH: un cebo que cruza servicios |
| Que la web usa Redis como caché | El plugin instalado y la configuración | Las claves de caché que hay dentro de Redis |
| Qué modelos de IA hay | La lista que devuelve su API | Las carpetas de modelos, desde la sesión SSH |
| Cuánta memoria queda libre | `free` en la sesión SSH | Baja cuando la API tiene un modelo cargado |

El cebo de la contraseña es deliberado. Un atacante que lee la configuración de WordPress y prueba esa
contraseña en el SSH revela exactamente el comportamiento que interesa estudiar: la reutilización
de credenciales robadas (PIR-3).

## Vulnerable, pero por una razón

Un servidor con fallos de hace diez años no es creíble: ya lo habría comprometido otro. El señuelo
está como lo tendría una agencia real a finales de 2026, casi al día, pero con las últimas
actualizaciones sin aplicar. Las vulnerabilidades que aparenta se publicaron o se corrigieron en
noviembre y diciembre de 2026.

| Servicio | Por qué sería vulnerable en la vida real |
|---|---|
| Web | La corrección de un plugin salió días después de la última vez que alguien entró a actualizar |
| Redis | La corrección para esa versión de Ubuntu solo llega a quien tiene soporte ampliado |
| API de IA | Se instaló para una prueba, funcionó y nadie volvió a tocarla |
| SSH | El sistema está parcheado; lo débil es la contraseña |

Ningún intento llega a tener efecto: el señuelo lo reconoce, lo registra con la vulnerabilidad que se
buscaba y responde lo que se vería en un servidor real. Qué vulnerabilidades se anuncian exactamente
no se publica, por la misma razón que [no se publica el perfil](../03-decisiones/02-perfil-unico.md).

## Cómo se genera

Todo sale de un **fichero de perfil privado**: la empresa, el sistema, las versiones, las personas,
las credenciales y los cebos. Unos scripts derivan de él el sistema de ficheros que ve el atacante
en Cowrie, los ficheros de configuración, la caché de Redis y las pruebas de realismo. Cambiar un
dato en el perfil y regenerar deja los cuatro señuelos de acuerdo.

Dos fuentes reales completan el perfil:

- **Los paquetes de Ubuntu 22.04.** El sistema de ficheros de Cowrie se construye con la lista de
  ficheros de los paquetes reales que tendría ese servidor, y los ficheros de configuración salen
  de esos mismos paquetes. No se inventa ninguna ruta.
- **Una instalación real de WordPress.** La web se montó de verdad en el laboratorio, con su
  contenido, su tema y sus plugins. De ella salen las respuestas que sirve el honeypot y los
  ficheros que aparecen en el disco.

## Datos ficticios, comprobados

- Los nombres de la empresa, sus clientes y su equipo se han buscado antes de usarlos, para no
  coincidir con negocios reales.
- Las imágenes de la web están dibujadas para el proyecto: mockups, iconos, logotipos de clientes
  inventados. Ninguna se ha descargado.
- La web **no tiene opiniones de clientes**. Una reseña con nombre y apellidos inventados,
  publicada como real en una web abierta, engaña a cualquier visitante, no solo al atacante. En
  su lugar hay casos de éxito contados por la propia agencia.
- El equipo aparece sin fotos: no se usan caras de personas reales ni retratos generados.
