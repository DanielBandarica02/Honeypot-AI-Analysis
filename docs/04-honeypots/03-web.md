# Web

> **En resumen.** La web parece un WordPress, pero no lo es. Es un servidor pequeño que devuelve
> las respuestas grabadas de una instalación real de WordPress, y se comporta como el Apache de
> Ubuntu en cada detalle. Un atacante ve la misma web que vería en un servidor de verdad. Puede
> probar contraseñas y lanzar exploits, pero no hay nada detrás que comprometer.

![Portada de la web del señuelo](../../screenshots/04-honeypots/web-portada.png)

*La web del señuelo en el laboratorio. La empresa es ficticia.*

## Por qué no un WordPress vulnerable de verdad

La tentación es instalar un WordPress con un plugin vulnerable y esperar. Tiene dos problemas: si
el exploit funciona, el atacante ejecuta código en una máquina real, y hay que contenerla y
reconstruirla cada vez.

Para responder a las preguntas del proyecto no hace falta. **El exploit viaja entero en la primera
petición**: la URL, los parámetros y la carga. Basta con registrar esa petición completa para saber
qué vulnerabilidad se buscaba, con qué herramienta y qué intentaba ejecutar (PIR-2). Se captura sin
ser vulnerable.

## Cómo se construyó

1. **Una instalación real.** En el laboratorio se montó un WordPress completo: el contenido de la
   agencia, su tema, el formulario de contacto y el plugin de caché.
2. **Se grabaron sus respuestas.** Las páginas, la API, el inicio de sesión con usuarios existentes
   y desconocidos, XML-RPC, el formulario, los errores y todos los ficheros estáticos.
3. **Un servidor que las sirve como Apache.** Mismas cabeceras y en el mismo orden, mismas páginas
   de error, mismos listados de directorio y la misma redirección al dominio cuando se entra por IP.
   Lo que no se grabó responde con la página 404 de WordPress, como haría el sitio real.

La versión de cada plugin también está elegida: la que tendría una web que se actualizó por última
vez unas semanas antes ([por qué](01-servidor-ficticio.md#vulnerable-pero-por-una-razón)).

El resultado: las herramientas que identifican servidores web lo reconocen como Apache sobre
Ubuntu con WordPress. Es lo que se quería.

![Inicio de sesión de WordPress](../../screenshots/04-honeypots/web-login.png)

*Inicio de sesión del señuelo, en el laboratorio.*

## Qué se registra

![Peticiones registradas por el honeypot web](../../screenshots/04-honeypots/soc-web.png)

*Tráfico de prueba propio, en el laboratorio: un navegador cargando el inicio de sesión y, al final, el
intento con su usuario y contraseña. Las IPs están tapadas.*

| Qué | Para qué sirve |
|---|---|
| Cada petición completa, con su cuerpo | El exploit, entero, aunque no funcione (PIR-2) |
| Credenciales del inicio de sesión y de XML-RPC, incluidas las que van en lote | Qué contraseñas prueban contra WordPress (PIR-3) |
| Uso de una contraseña cebo | Alguien ha leído la configuración por otra vía y la reutiliza |
| Huella del cliente HTTP (JA4H) | Agrupar herramientas aunque cambien de IP o de navegador falso |
| Etiquetas automáticas | Inicio de sesión, XML-RPC, pingback, peticiones en lote, formulario y candidatos a explotación conocida |
| La vulnerabilidad que se intentaba explotar, si se reconoce | Saber cuánto tarda en llegar un exploit desde que se publica el fallo (PIR-2) |

## Qué no hace

- **No ejecuta PHP.** No hay intérprete: nada de lo que se envía puede ejecutarse.
- **No publica lo que se sube.** El formulario responde como el real, pero lo enviado no aparece
  en la web ni se ejecuta. Los cuerpos grandes se guardan aparte, como prueba.
- **No envía correo.** Los mensajes del formulario se registran; no salen a ningún sitio.
- **No inicia conexiones.** El honeywall le niega cualquier salida ([contención](05-contencion.md)).
