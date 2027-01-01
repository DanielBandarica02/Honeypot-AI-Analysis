# Realismo

> **En resumen.** Un señuelo que se delata recibe menos atacantes humanos y sesiones más pobres.
> Por eso el realismo no se da por bueno a ojo: se mide. Más de 200 comprobaciones automáticas
> hacen lo que haría alguien buscando señales de honeypot. Se completan con pruebas adversarias:
> atacarlo buscando lo que esas comprobaciones no ven y compararlo con software real.

## Cómo se mide

Las pruebas se conectan a los cuatro servicios como lo haría un atacante. Todas se han ejecutado contra
el servidor del laboratorio. Son cuatro conjuntos:

- **Realismo.** Compara lo que responde cada servicio con el perfil y con los demás.
- **Detección.** Aplica las técnicas que se usan para reconocer un honeypot. Pasar significa que no
  lo reconocen.
- **Cebos.** Lanza sondas inofensivas de vulnerabilidades recientes y comprueba que la respuesta es
  la que daría un servidor afectado.
- **Cebos para agentes de IA.** Comprueba que los cebos dirigidos a asistentes de IA cuadran entre
  servicios, responden y quedan registrados. Para qué sirven se explica en
  [Autoría](../06-panel/06-autoria.md#cebos-para-agentes-de-ia).

| Área | Realismo | Detección | Cebos | Qué comprueban, por ejemplo |
|---|---|---|---|---|
| SSH | 47 | 49 | 1 | El banner y los algoritmos, el núcleo y el arranque, procesos y usuarios coherentes, el contenido real de los ficheros, la shell interactiva |
| Web | 29 | 25 | 5 | Cabeceras y orden de Apache, la versión de WordPress en todas partes, páginas de error, listados, redirecciones, XML-RPC, la API pública |
| Redis | 14 | 10 | 4 | Versión y sistema operativo, configuración, errores idénticos a los de Ubuntu, la caché poblada con la misma web |
| API de IA | 13 | 5 | 7 | Rutas, cabeceras y errores como los originales, el ritmo de las respuestas, los modelos |
| Entre servicios | 4 | – | – | El mismo arranque en SSH y Redis; la misma versión de WordPress, la misma configuración y los mismos modelos en la red y en el disco |
| **Total** | **107** | **89** | **17** | |

El cuarto conjunto suma otras 7, repartidas entre SSH y la web: 220 en total.

En el servidor del laboratorio, el 31 de diciembre de 2026, con los cuatro contenedores en marcha y los
señuelos recién actualizados, pasaron las 220. El único aviso es el certificado autofirmado de la web,
propio del laboratorio: en producción lo emite una autoridad reconocida. Lo que se comprobó ese día está
en [Pruebas](../05-ingesta/08-pruebas.md#los-señuelos).

## Qué se encontró por el camino

Las pruebas y la revisión manual sacaron fallos que, sin corregir, delataban el señuelo:

| Hallazgo | Por qué delataba | Corrección |
|---|---|---|
| Cowrie cerraba la conexión antes de responder a un comando remoto | Los bots que ejecutan un comando sin abrir terminal no recibían nada | El comando arranca tras la respuesta |
| `cat` de ficheros de WordPress en subcarpetas devolvía vacío | Leer la versión de WordPress es de lo primero que se hace | El código y los textos reales están en el sistema de ficheros |
| Las claves secretas de `wp-config.php` seguían un patrón visible | Las reales son aleatorias; un patrón es una firma | Claves aleatorias con el formato de WordPress |
| El SSH ofrecía algoritmos de una versión de OpenSSH muy posterior | Un escáner de SSH lo ve sin necesidad de entrar | La misma lista, en el mismo orden, que la versión que dice ser |
| Redis mostraba como cliente la dirección del filtro, no la del atacante | Un atacante ve su propia conexión con una IP que no es la suya | Se reescribe con la dirección real |
| Las carpetas de imágenes de la web tenían la fecha del día de montaje | Un listado con todo creado el mismo día es una instalación recién hecha | Cada carpeta lleva la fecha de su último fichero |
| La versión de WordPress no cuadraba con la del plugin de formularios | Un plugin más moderno que el WordPress que lo ejecuta no se puede instalar | Versión del plugin compatible |
| Las tuberías se ejecutaban una orden detrás de otra | Medir el tiempo de una tubería basta para notar que no hay procesos detrás | Un intérprete propio que las resuelve a la vez, como bash |
| Unas cien órdenes habituales no respondían nada | Las herramientas de reconocimiento las usan en cadena | Responden con datos coherentes con el resto del servidor |
| La caché de la web guardaba una página con la dirección del laboratorio | Quien lea ese fichero por SSH ve que la web se construyó en otro sitio | La misma página que sirve la web, byte a byte |

## Pruebas adversarias

Las pruebas automáticas comprueban lo que se sabe que hay que comprobar. Las adversarias buscan lo
contrario: encontrar algo que nadie había previsto. Se hicieron de dos formas:

1. **Contra el software real.** Un Ubuntu, un Apache con WordPress, un Redis y un OpenSSH auténticos
   al lado del señuelo, comparando orden a orden y cabecera a cabecera lo que responde cada uno.
2. **Con las herramientas del atacante.** LinEnum, lse y linpeas completos dentro de la sesión SSH.
   Recorren todo el sistema en busca de datos y formas de escalar privilegios, y cualquier respuesta
   vacía o absurda salta a la vista.

Las señales encontradas se corrigieron, y muchas pasaron a ser pruebas automáticas. Por eso el
conjunto ha crecido: empezó con 71 comprobaciones.

## Límites conocidos

Lo que no se puede corregir con estas herramientas, y se declara:

- **La shell es una imitación.** Sigue el comportamiento de bash y lleva respuestas para cientos de
  órdenes, pero no hay un sistema operativo detrás. Compilar un programa o cargar un módulo del
  núcleo no puede funcionar como en un servidor real.
- **La web solo responde lo que se grabó.** Una ruta de PHP que no existía en la instalación real
  devuelve el 404 de WordPress, igual que el sitio de verdad; pero un formulario que no se grabó no
  funciona.
- **El modelo de IA no razona.** Contesta como un modelo pequeño a lo habitual, pero una conversación
  larga y exigente acaba por notarse.
- **Un humano atento puede notarlo.** El objetivo es la amenaza automatizada, que no hace esas
  comprobaciones ([alcance](../01-concepto/02-alcance.md)).
