# Seguridad del panel

> **En resumen.** El panel muestra datos que escribe el atacante, así que se trata como cualquier
> otra superficie expuesta a entrada hostil. Solo puede hacer lo que necesita, solo escucha en el
> propio equipo, no ejecuta nada de lo que muestra y verifica cada conexión.

## Mínimo privilegio

El panel no usa el administrador de OpenSearch. Usa dos usuarios, cada uno con lo justo:

| Usuario | Puede | No puede |
|---|---|---|
| Lectura | Leer todos los índices del proyecto | Escribir nada |
| Revisión | Leer y actualizar casos e informes | Borrar; tocar eventos o indicadores |

Cada vez que se cargan datos, una prueba automática comprueba que estos permisos siguen siendo
exactamente esos: que la lectura no escribe, que la revisión no borra y que no puede crear
eventos.

Además, las escrituras solo tocan campos concretos: el estado, la nota, la firma y el historial
de la revisión de un caso, o el estado, el texto, la aprobación y el historial de un informe.

## Un historial que no se puede maquillar

Cada caso e informe guarda quién hizo qué y cuándo. Cada entrada se sella con HMAC-SHA256 sobre
la anterior y una clave que solo tienen la API del panel y el cargador. Quien tenga acceso de
escritura directo a la base de datos puede cambiar una entrada, pero no recalcular los sellos:
el panel lo detecta y marca la cadena como rota desde ese punto. Lo que no cubre es borrar el
documento entero; para eso están las copias de seguridad y que ningún usuario del panel pueda
borrar.

## Un catálogo cerrado

Ni la web ni el asistente pueden enviar una consulta propia a OpenSearch. La API solo ejecuta las
consultas del catálogo, con parámetros validados contra una lista de valores permitidos. Una
consulta desconocida o un parámetro fuera de rango se rechaza antes de llegar a la base de datos.

## Solo en el propio equipo

El panel escucha únicamente en la interfaz local. Eso no basta por sí solo: una web maliciosa
abierta en el mismo navegador puede intentar hablar con servicios locales. Por eso:

| Ataque | Defensa |
|---|---|
| DNS rebinding: un dominio ajeno que resuelve a la máquina local | Se rechaza cualquier petición cuyo `Host` no sea el propio equipo |
| CSRF: un formulario de otra web que envía una aprobación | Las escrituras exigen JSON y un `Origin` del propio panel |
| Incrustar el panel en otra página | Prohibido por la política de contenido |

## Lo que se muestra no se ejecuta

- **Sin HTML de los datos.** Comandos, rutas y agentes de usuario se pintan como texto; el
  Markdown de los informes se muestra sin HTML.
- **Política de contenido estricta.** Solo se cargan scripts, estilos y fuentes del propio panel.
  Las fuentes van incluidas: el panel no hace ninguna petición a terceros. Los enlaces a ATT&CK y
  ATLAS solo se abren al pulsarlos y no revelan la página de origen.
- **El modelo del asistente no ve los datos** ([el asistente](02-asistente.md)).
- **El monitor de la IA recibe cifras, no prompts ni respuestas** ([monitor IA](05-monitor-ia.md)). Lo
  único con texto es el mensaje de un fallo, que llega recortado y se muestra como texto.
- **Los prompts del señuelo de IA se muestran como texto.** Los escribe el atacante: el panel no los
  ejecuta ni se los pasa a su asistente. El motor de triaje sí los analiza, como un dato más
  ([defensas](../07-ai-security/02-defensas.md)).
- **Errores sin detalles.** Un fallo interno devuelve un mensaje genérico; el detalle queda en
  los registros del servidor.

## Conexiones verificadas

La conexión con OpenSearch va siempre cifrada y se verifica contra la autoridad de certificación
del nodo, incluido el nombre del certificado. Nunca se desactiva la verificación. El contenedor
del panel solo recibe el certificado público de esa autoridad, no las claves privadas del nodo.

## Contenedores

Igual que los honeypots: sistema de ficheros de solo lectura, sin capacidades, sin escalada de
privilegios y con un usuario sin privilegios.

## Qué se descartó

**Inicio de sesión.** Mientras el panel solo sea accesible desde el propio equipo, una
contraseña más no protege frente a ninguna amenaza nueva. Si algún día se accede desde fuera,
irá detrás de autenticación y del túnel, no expuesto directamente.

**Dejar que el modelo redacte las respuestas.** Daría respuestas más naturales, pero pondría el
texto del atacante delante del modelo. No compensa.
