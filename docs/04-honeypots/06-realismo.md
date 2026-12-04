# Realismo

> **En resumen.** Un señuelo que se delata recibe menos atacantes humanos y sesiones más pobres.
> Por eso el realismo no se da por bueno a ojo: se mide. Un conjunto de 71 comprobaciones hace lo
> que haría alguien buscando señales de honeypot, y todas pasan. Se completan con pruebas
> adversarias: atacarlo desde fuera buscando lo que esas comprobaciones no ven.

## Cómo se mide

Las pruebas se conectan a los tres servicios como lo haría un atacante y comparan lo que responden
con el perfil y entre sí. Se ejecutan contra el laboratorio y, antes de exponer nada, contra el
servidor.

| Área | Pruebas | Qué comprueban, por ejemplo |
|---|---|---|
| SSH | 38 | El banner y los algoritmos de cifrado, el núcleo y el arranque, procesos y usuarios coherentes, comandos que no deberían existir, el contenido real de los ficheros, la shell interactiva |
| Web | 19 | Cabeceras y orden de Apache, la versión de WordPress en todas partes, páginas de error, listados de directorio, redirecciones, XML-RPC, la API pública |
| Redis | 12 | Versión y sistema operativo, configuración, respuestas de error idénticas a las de Ubuntu, la caché poblada con la misma web, la dirección del cliente |
| Entre servicios | 2 | El mismo día de arranque en SSH y en Redis, la misma versión de WordPress por HTTP y en el disco |

## Qué se encontró por el camino

Las pruebas y la revisión manual sacaron fallos que, sin corregir, delataban el señuelo:

| Hallazgo | Por qué delataba | Corrección |
|---|---|---|
| Cowrie cerraba la conexión antes de responder a un comando remoto | Los bots que ejecutan un comando sin abrir terminal no recibían nada | El comando arranca tras la respuesta |
| `cat` de ficheros de WordPress en subcarpetas devolvía vacío | Leer la versión de WordPress es de lo primero que se hace | El código y los textos reales están en el sistema de ficheros |
| Las claves secretas de `wp-config.php` seguían un patrón visible | Las reales son aleatorias; un patrón es una firma | Claves aleatorias con el formato de WordPress |
| El SSH ofrecía algoritmos de una versión de OpenSSH muy posterior | Un escáner de SSH lo ve sin necesidad de entrar | Lista y orden de la versión que dice ser |
| Redis mostraba como cliente la dirección del filtro, no la del atacante | Un atacante ve su propia conexión con una IP que no es la suya | Se reescribe con la dirección real |
| Las carpetas de imágenes de la web tenían la fecha del día de montaje | Un listado con todo creado el mismo día es una instalación recién hecha | Cada carpeta lleva la fecha de su último fichero |
| La versión de WordPress no cuadraba con la del plugin de formularios | Un plugin más moderno que el WordPress que lo ejecuta no se puede instalar | Versión del plugin compatible |

## Límites conocidos

Lo que no se puede corregir con estas herramientas, y se declara:

- **El cifrado del SSH no es idéntico al de OpenSSH.** Cowrie no implementa varios algoritmos que
  el OpenSSH de Ubuntu 22.04 ofrece. Lo que se ofrece está en el mismo orden, pero una herramienta
  de huellas de SSH podría distinguirlo. Es un límite de cualquier Cowrie.
- **La web solo responde lo que se grabó.** Una ruta de PHP que no existía en la instalación real
  devuelve el 404 de WordPress, igual que el sitio de verdad; pero un formulario que no se grabó no
  funciona.
- **Un humano atento puede notarlo.** Basta con intentar compilar algo o mirar el comportamiento
  del sistema en detalle. El objetivo es la amenaza automatizada, que no hace esas comprobaciones
  ([alcance](../01-concepto/02-alcance.md)).

## Pruebas adversarias

Las 71 pruebas comprueban lo que se sabe que hay que comprobar. Las pruebas adversarias buscan lo
contrario: una máquina atacante del laboratorio ataca el servidor con un único objetivo, descubrir
si es un señuelo. Cada señal que encuentra se corrige y se vuelve a atacar, hasta que deja de
encontrar alguna. Solo entonces el servidor se expone a internet.
