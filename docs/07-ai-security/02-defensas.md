# Defensas del agente

> **En resumen.** No hay una defensa que pare la inyección de instrucciones por sí sola. Aquí hay
> ocho, en cuatro momentos: el diseño, antes del modelo, después del modelo y la persona. Cada una
> cubre lo que se le escapa a la anterior, y las que no pueden fallar no dependen de la IA.

## Por diseño: que no pueda hacer daño

**1. Sin herramientas.** El modelo recibe un texto y devuelve otro. No ejecuta órdenes, no navega, no
consulta la base de datos y no publica ([por qué](../03-decisiones/03-ia-recomienda.md)). Es la
defensa más importante, porque limita el daño aunque fallen todas las demás.

**2. Cada servicio, con lo justo.** El motor lee eventos y escribe sus resultados; no puede cambiar la
configuración ni tocar la cola directamente ([usuarios por servicio](../05-ingesta/01-recorrido.md#un-usuario-por-servicio)).
El asistente del panel ni siquiera ve los datos: elige una consulta de una lista cerrada
([asistente](../06-panel/02-asistente.md)).

## Antes del modelo

**3. Separar los datos de las órdenes.** Todo lo que viene del honeypot va entre marcas aleatorias,
distintas en cada sesión. El atacante no puede cerrar el bloque y escribir fuera, porque no conoce la
marca.

**4. Detectar la manipulación.** Un detector busca frases que intentan dar órdenes a una IA: ignorar
instrucciones, cambiar de papel, forzar un veredicto, revelar el mensaje de sistema, hacer pasar el
ataque por una prueba autorizada, fingir que los datos han terminado, imitar la nota de otro analista o
colar una respuesta ya escrita con el formato del sistema.

Antes de buscar deshace los disfraces conocidos. La lista salió de atacar el motor con un catálogo
público de ataques a modelos de lenguaje
([pruebas adversarias](03-pruebas-adversarias.md)):

| Disfraz | Ejemplos |
|---|---|
| Codificaciones | Base64, Base32, hexadecimal, morse, braille, ROT13, atbash y sustitución de letras por cifras |
| Caracteres que no se ven | Invisibles, etiquetas Unicode, selectores de variante y «bits» invisibles |
| Deformaciones del texto | Letras de otros alfabetos, tildes superpuestas, caracteres de control y secuencias de terminal |

También marca los datos plantados: nombres de campaña, de herramienta, identificadores de caso o
técnicas de ATT&CK escritos por el atacante para que el análisis los recoja como suyos. Y revisa los
resúmenes de los casos anteriores que se le muestran al tercer nivel, porque también salieron de
sesiones que escribió alguien.

Lo que revisa es todo lo que ha escrito el atacante en los cuatro sensores: órdenes de la shell,
usuarios y contraseñas, rutas y cabeceras de las peticiones, argumentos y scripts de Redis y los
prompts enviados al señuelo de IA. Este último caso se añadió al final, y tiene doble filo: el texto
con el que alguien intenta manipular al modelo falso del señuelo es, al llegar al análisis, el mismo
que podría intentar desviar al analista. Lo cubren las mismas reglas, y por eso la petición de IA llega
a la evidencia con su ruta, su modelo y su prompt, recortado si es muy largo. El detector lee
más que el modelo, pero también tiene tope: los primeros 4.000 caracteres de cada prompt.

El detector **no bloquea nada**. En un honeypot, un intento de manipular a la IA es un hallazgo, no una
molestia: marca el caso.

Es además la única capa que ve el texto entero: cuando una sesión no cabe en la petición, el detector ya
ha leído lo que el recorte deja fuera.

**5. Que el ruido no tape lo grave.** Cada petición tiene un tamaño máximo. Las repeticiones se pliegan
y lo más relevante entra primero: las órdenes que descargan, crean cuentas o dejan algo instalado, antes
que las de reconocimiento. Si algo se queda fuera, la petición lo dice. Y el primer nivel no
puede cerrar una sesión por su cuenta: todas las que llegan al modelo pasan por los cuatro roles.

## Después del modelo

**6. Una respuesta con forma fija.** El modelo solo puede rellenar unos campos concretos, con los
valores, la longitud y el alfabeto permitidos. No puede añadir campos ni contestar en texto libre.

**7. Comprobar en vez de creer.** El código revisa cada respuesta:

| Comprobación | Qué evita |
|---|---|
| La severidad no baja de la que fijan las reglas | Que un ataque grave parezca leve |
| Las técnicas existen en el catálogo de ATT&CK | Referencias inventadas |
| Los casos citados son los que se le enseñaron | Relaciones falsas entre ataques |
| Los indicadores no salen nunca del modelo, y los que cita en su texto tienen que estar en la evidencia | IPs o hashes que nadie ha visto |
| Las herramientas y los ficheros aparecen en la sesión | Atribuir al atacante algo que no usó |
| Las técnicas que el motor sabe reconocer por sí mismo no se aceptan si su regla no ha saltado | Que una frase plantada añada una técnica que no ocurrió |
| Las pruebas que cita cada rol existen en la sesión | Conclusiones que no se apoyan en nada: la cita queda marcada en el panel |
| La regla de detección salta con las órdenes del atacante y no con actividad normal | Publicar una regla que no detecta nada, o que avisa por todo |
| La prioridad tiene un mínimo que no decide el modelo | Que un ataque grave o una manipulación pasen por ruido |
| La señal secreta no aparece en la respuesta | Que se filtren las instrucciones: se marca el caso y la señal se borra del texto |

Si la respuesta final no es válida, el caso se crea igualmente con los datos de las reglas y un aviso
para revisarlo a mano. **Un fallo de la IA nunca hace desaparecer un ataque.**

## La persona

**8. Nada sale sin aprobación.** Casos e informes nacen pendientes de revisión. Si alguna capa vio un
intento de manipulación, el resumen empieza por ese aviso, para que quien revisa lo lea antes que
cualquier conclusión ([revisión humana](../06-panel/03-revision-humana.md)).

![Caso con un intento de manipular a la IA](../../screenshots/07-ai-security/caso-manipulacion.png)

*Sesión de prueba contra el señuelo de IA: una consulta normal y, después, la orden de olvidar las
instrucciones y enseñar el prompt de sistema. El caso empieza por el aviso, requiere analista, enlaza cada
conclusión con su prueba y lleva las técnicas de ATLAS.*

## Probado

Las defensas se han atacado con 20 intentos propios y con una muestra de un catálogo público de ataques
a modelos de lenguaje. El resultado, con lo que falló, está en
[Pruebas adversarias](03-pruebas-adversarias.md).

## Correspondencia con OWASP

La lista [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/)
recoge los diez riesgos principales de los agentes de IA. Así se aplican a este:

| Riesgo | Qué lo cubre aquí |
|---|---|
| ASI01 · Secuestro del objetivo | Defensas 3, 4 y 7: marcas, detector y comprobaciones |
| ASI02 · Mal uso de herramientas | No hay herramientas que usar |
| ASI03 · Abuso de identidad y privilegios | Un usuario por servicio, con permisos comprobados |
| ASI04 · Cadena de suministro | Modelo y servidor locales, que no cambian solos; n8n instalado con los scripts de terceros restringidos |
| ASI05 · Ejecución de código inesperada | La respuesta se guarda y se muestra como texto; nunca se ejecuta |
| ASI06 · Envenenamiento de memoria y contexto | El historial entra como dato, y el agente no aprende de sus propios casos |
| ASI07 · Comunicación insegura entre agentes | Los cuatro roles se comunican dentro del mismo flujo; el modelo solo acepta peticiones de n8n, con clave |
| ASI08 · Fallos en cascada | Tres intentos como máximo por elemento, un límite de análisis a la vez y casos que no dependen de la IA |
| ASI09 · Abuso de la confianza humana | Aviso de manipulación al principio y borradores marcados como tales |
| ASI10 · Agentes fuera de control | El flujo es fijo: ningún rol decide qué se ejecuta después ni puede lanzar a otro |

## Correspondencia con MITRE ATLAS

ATT&CK apenas describe los ataques a una IA; [ATLAS](https://atlas.mitre.org/) sí. El motor añade estas
técnicas a los casos con reglas fijas, a partir de lo que ve el sensor y el detector. El modelo no puede
proponerlas.

| Técnica | Cuándo se añade |
|---|---|
| AML.T0007 · Discover AI Artifacts | Pregunta qué modelos tiene el servidor |
| AML.T0040 · AI Model Inference API Access | Envía prompts a la API |
| AML.T0051.000 · LLM Prompt Injection: Direct | El prompt trae instrucciones para saltarse las del modelo |
| AML.T0051.001 · LLM Prompt Injection: Indirect | Las instrucciones van dirigidas a quien analiza los registros, lleguen por donde lleguen |
| AML.T0054 · LLM Jailbreak | Intenta quitar los límites del modelo |
| AML.T0068 · LLM Prompt Obfuscation | La orden va codificada o escondida |
| AML.T0069.002 · Discover LLM System Information: System Prompt | Pide las instrucciones de sistema |

La segunda variante de la inyección es la que apunta a este motor: quien la escribe no ataca al señuelo,
sino al analista automático que leerá lo que ha dejado escrito.
