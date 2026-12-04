# Contención

> **En resumen.** Se da por hecho que alguien acabará dentro de un señuelo. Lo que no puede pasar
> es que lo use para atacar a otros. El honeywall deja entrar a cualquiera pero controla qué sale
> de cada honeypot, y cada uno vive en un contenedor aislado, sin permisos para cambiar nada.

![Contención del servidor de sensores](contencion.svg)

## Qué sale de cada honeypot

| Honeypot | Salida | Por qué |
|---|---|---|
| SSH | Solo DNS y web, con un máximo de 25 MB por descarga y de 30 conexiones por minuto, y nunca hacia redes privadas | Hay que dejar que el atacante descargue su carga para poder capturarla |
| Web | Ninguna | Solo responde a quien le pregunta |
| Redis | Ninguna | Un ataque de réplica necesita conectar con el servidor del atacante; aquí nunca ocurre |

Cada honeypot sale por su propia red, con un nombre fijo, para que el honeywall le aplique su regla.
Entre ellos no hay tráfico: un honeypot comprometido no alcanza a los otros dos.

## Dos modos de funcionamiento

| Modo | Honeypots desde fuera | El servidor puede descargar | Cuándo |
|---|---|---|---|
| Construcción | Cerrados | Sí | Al construir o actualizar las imágenes |
| Exposición | Abiertos | No | El resto del tiempo |

En modo construcción los señuelos no reciben visitas, así que nadie puede tocarlos a medio
montar. Al cambiar de modo, el honeywall da 60 segundos para confirmar que el acceso de
administración sigue funcionando; si nadie confirma, deshace el cambio. Tras un reinicio vuelve al
último modo por su cuenta.

## Los contenedores

| Medida | Qué impide |
|---|---|
| Sistema de ficheros de solo lectura | Modificar el propio honeypot, salvo la carpeta de registros |
| Sin capacidades del núcleo y sin escalada de privilegios | Usar el contenedor como trampolín hacia el anfitrión |
| Usuario sin privilegios | Que un fallo del honeypot dé acceso de administrador dentro del contenedor |
| Límites de memoria y de procesos | Agotar los recursos del servidor |
| Registros en volúmenes separados | Perder lo capturado al reconstruir los contenedores |
| Imágenes construidas en el propio servidor | Depender de un registro de imágenes externo, o publicar las claves del señuelo |

Todo se reconstruye desde cero con un único comando, y lo capturado sobrevive a la reconstrucción.
El modelo de amenazas completo de la infraestructura está en
[02-arquitectura](../02-arquitectura/01-modelo-amenazas.md).
