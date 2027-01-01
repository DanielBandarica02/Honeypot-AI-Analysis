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
| API de IA | Ninguna | Pedirle que descargue un modelo es una forma de hacer que se conecte donde quiera el atacante |

Cada honeypot sale por su propia red, con un nombre fijo, para que el honeywall le aplique su regla.

Los cuatro comparten además una red interna que no tiene salida. Es necesaria para que el engaño se
sostenga: en un servidor real, quien entra por SSH puede consultar la web, la caché o el modelo de IA
desde dentro. Lo que llega por esa red queda marcado como actividad interna.

## Comprobado desde dentro

Las reglas no se dan por buenas al escribirlas. En el laboratorio, con el honeywall en modo exposición,
se intentó conectar desde dentro de cada contenedor:

| Destino | SSH | Web | Redis | API de IA |
|---|---|---|---|---|
| Internet, por HTTPS | Llega, previsto | Bloqueado | Bloqueado | Bloqueado |
| Colector, a través del túnel | Bloqueado | Bloqueado | Bloqueado | Bloqueado |
| Red de casa: indexer, n8n y modelo | Bloqueado | Bloqueado | Bloqueado | Bloqueado |
| Administración del propio servidor | Bloqueado | Bloqueado | Bloqueado | Bloqueado |
| Los otros honeypots, por la red interna | Llega, previsto | Llega, previsto | Llega, previsto | Llega, previsto |

La cuarta fila salió mal la primera vez: los cuatro alcanzaban el acceso de administración de su
propio servidor. Las reglas controlaban lo que salía hacia fuera, y ese destino no salía. Se corrigió
con una regla más, probada antes en una réplica.

El 31 de diciembre de 2026, tras actualizar los señuelos, se repitió la comprobación desde los
contenedores de la web y de la API de IA hacia internet, n8n y el colector: todo siguió bloqueado.
Ningún servidor se abre a internet sin pasar la tabla completa
([puesta en producción](../08-produccion/01-puesta-en-produccion.md#antes-de-abrir)).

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
