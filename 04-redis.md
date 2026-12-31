# Redis

> **En resumen.** Un Redis abierto a internet sin contraseña es una de las puertas favoritas de los
> bots de criptominería. El señuelo es un Redis real, el que trae Ubuntu, con los datos de caché de
> la web de la agencia. Delante tiene un filtro que lo deja todo a la vista pero corta, justo antes
> de que surtan efecto, las órdenes que comprometerían el servidor. Al atacante se le responde lo
> mismo que respondería un Redis real.

![Órdenes registradas por el honeypot de Redis](../../screenshots/04-honeypots/soc-redis.png)

*Tráfico de prueba propio, en el laboratorio: un cliente se conecta y pide información del servidor. La
IP está tapada.*

## Cómo atacan los bots mineros

La cadena es casi siempre la misma, y aprovecha funciones legítimas de Redis:

1. **Reconocimiento.** Piden la información del servidor y listan las claves.
2. **Cambian el directorio de trabajo** a uno que el sistema lea por su cuenta: el de tareas
   programadas o la carpeta `.ssh` de un usuario.
3. **Escriben una clave** cuyo contenido es una línea de cron que descarga y ejecuta un script, o
   una clave SSH pública propia.
4. **Cambian el nombre del fichero de volcado** y **ordenan guardar**. Redis escribe la base de datos
   en disco, y con ella esa línea, donde el sistema la ejecutará.
5. Como alternativa, lo **convierten en réplica de un servidor suyo**, que le envía un módulo
   malicioso para cargarlo, o intentan ejecutar código con scripts Lua.

Cada paso deja su rastro: la URL del script, la clave SSH, el servidor maestro. Es justo lo que
responde a PIR-4.

## Por qué un Redis real detrás de un filtro

| Alternativa | Por qué no |
|---|---|
| Un Redis real sin más | Al cuarto paso, el servidor queda comprometido de verdad |
| Un emulador escrito desde cero | Se delata en cuanto se le pide algo poco habitual: cada respuesta tiene que coincidir byte a byte |
| **Un Redis real detrás de un filtro** | Las respuestas normales son auténticas porque las da Redis; el filtro solo actúa en las peligrosas |

## Qué hace el filtro

- **Deja pasar** las órdenes de lectura y escritura de datos: el atacante ve una caché viva.
- **Intercepta** las órdenes que tocan el sistema: cambiar la configuración, guardar en disco,
  replicar de otro servidor, cargar módulos o apagar el servicio.
- **Intercepta también los datos manipulados.** Las vulnerabilidades más recientes de Redis no
  necesitan una orden rara: basta con restaurar un valor o consultar un contador preparado para
  corromper la memoria. El filtro los reconoce y no llegan al Redis real.
- **Distingue los scripts.** Un script Lua inofensivo lo resuelve el Redis real; uno que intenta
  salir de su entorno se queda en el filtro.
- **Responde como lo haría Redis en ese servidor.** Si el directorio pedido está protegido o no
  existe, contesta con el mismo error que daría un Redis de Ubuntu. Si el destino sería válido,
  contesta que todo ha ido bien, pero no escribe nada.
- **Corrige los datos que delatarían el montaje**, como el sistema operativo, las rutas o la
  dirección de quien está conectado, para que coincidan con el resto del servidor ficticio.
- **Repone la caché** si alguien la borra, como haría WordPress al volver a llenarla.

## Qué se registra

| Qué | Para qué sirve |
|---|---|
| Cada orden, con sus argumentos y si se interceptó | Reconstruir la cadena completa del ataque |
| El directorio y el fichero donde intentó escribir | Distinguir persistencia por cron de persistencia por clave SSH |
| URLs, líneas de cron y claves SSH dentro de los valores | Indicadores de infraestructura de descarga y de acceso |
| El servidor al que intenta replicarse | La infraestructura de mando de la campaña |
| Los scripts Lua que intenta ejecutar | Variantes de explotación del motor de scripts |
| La vulnerabilidad que se intentaba explotar, si se reconoce | Separar al minero de siempre de quien prueba algo nuevo |
