# SSH

> **En resumen.** El acceso SSH es un Cowrie: una shell que parece un servidor Ubuntu, pero no
> ejecuta nada real. Un Cowrie sin tocar se reconoce en segundos, así que se corrigió todo lo que
> lo delataba. El atacante entra con una contraseña débil tras unos cuantos intentos, como en un
> servidor real mal protegido, y a partir de ahí cada comando queda registrado.

![Una sesión por SSH vista desde el defensor](../../screenshots/04-honeypots/soc-ssh.png)

*Sesión de prueba propia, lanzada en el laboratorio: dos intentos fallidos, la entrada al tercero, el
reconocimiento habitual de un bot y una descarga. La IP y la contraseña buena están tapadas.*

## Por qué Cowrie

Es un honeypot de interacción media: emula el protocolo y la shell, registra cada comando y guarda
lo que el atacante descarga, pero nunca lo ejecuta
([por qué interacción media](../03-decisiones/00-interaccion-media.md)). Para la amenaza
oportunista basta: un bot sigue un guion y no comprueba si hay un núcleo real detrás.

## Qué delata a un Cowrie sin tocar

Cowrie es público, y quien busca señuelos conoce sus valores de fábrica. Lo que se cambió:

| Lo que lo delataba | Cómo queda |
|---|---|
| Usuario `phil`, máquina `svr04`, sistema Debian antiguo, procesos de ejemplo | Usuarios, procesos, núcleo y ficheros de un Ubuntu 22.04, generados desde el perfil y los paquetes reales |
| Acepta cualquier contraseña, o una lista fija | Política propia: credencial de diccionario **y** un número de intentos previo, distinto por IP; las derivadas de la empresa entran a la primera ([decisión](../03-decisiones/05-politica-de-acceso.md)) |
| Ofrece algoritmos de cifrado que el OpenSSH de Ubuntu 22.04 no tiene | Ofrece exactamente la misma lista que esa versión, en el mismo orden |
| Al ejecutar un comando remoto, cerraba la conexión antes de responder: muchos bots fallaban | El comando arranca después de la respuesta, como en un servidor real |
| `cat` de muchos ficheros devolvía vacío aunque el listado dijera que tenían contenido | Los ficheros de configuración y el código de la web tienen su contenido real |
| `ls` con fechas en formato ISO y en hora UTC | Formato y zona horaria de un Ubuntu en España |
| `>>` vaciaba el fichero en vez de añadir, justo al plantar una clave SSH | Añade al final, como en bash |
| Existían `ifconfig`, `netstat` y `python`, que un Ubuntu Server 22.04 no trae | No existen; `ip`, `ss` y `python3` sí, con salidas coherentes |
| `ps`, `uptime`, `w` y `date` se contradecían entre sí | Todos parten del mismo arranque y de la misma hora local |
| Fallaban las tuberías, los bucles y otras construcciones de un script normal | Un intérprete propio que sigue el comportamiento de bash, sin ejecutar nada en el sistema |
| Desde la shell no respondía ningún otro servicio del servidor | La web, Redis y la API de IA contestan también desde dentro, por una red interna sin salida |

## Qué se registra

| Evento | Para qué sirve |
|---|---|
| Cada usuario y contraseña probados, en orden | Saber qué listas usan los bots y detectar credenciales nuevas (PIR-3) |
| La primera credencial válida y la entrada, por separado, con el tipo de credencial | Medir cuánto tarda un bot en acertar sin contar la espera que añade el honeypot ([qué queda registrado](../03-decisiones/05-politica-de-acceso.md#qué-queda-registrado)) |
| Cada comando, tal cual se escribió | Reconstruir los primeros minutos tras el acceso (PIR-1) |
| Cómo llegó cada orden: letra a letra, con correcciones, de una vez o sin terminal | Distinguir a una persona de un programa ([autoría](../06-panel/06-autoria.md)). Al evento solo se añade esa conclusión, no las pulsaciones |
| Cada descarga, con su URL y su hash | Identificar cargas y la infraestructura que las sirve, sin ejecutarlas |
| La sesión completa, grabada | Revisarla después como si se viera la pantalla del atacante |
| El uso de la contraseña cebo de la web, identificado como tal en el registro | Reutilización de una credencial robada entre servicios |

## Qué no puede hacer el atacante

Nada de lo que escribe se ejecuta en una máquina real. Las descargas pasan por el honeywall, que
solo permite tráfico web con un tope de tamaño y nunca hacia redes privadas. El contenedor es de
solo lectura salvo la carpeta donde Cowrie guarda sus registros
([contención](05-contencion.md)).
