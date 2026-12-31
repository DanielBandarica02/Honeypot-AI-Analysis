# Alcance y límites de la fuente

Declarar las limitaciones de la fuente forma parte del análisis. Un informe que no las declara
invita a conclusiones que los datos no sostienen.

## Qué captura esta fuente

- Credenciales probadas contra SSH, el inicio de sesión de WordPress y Redis
- Secuencias de comandos ejecutadas tras un acceso válido
- Mecanismos de persistencia intentados
- Peticiones de explotación contra aplicaciones web conocidas
- Cadenas de abuso de servicios de datos expuestos
- Peticiones a una API de IA abierta: modelos pedidos, prompts e intentos de explotación
- Comandos de ejecución intentados, y la carga descargada con su hash
- Reutilización de credenciales entre servicios, mediante cebos sembrados
- Rasgos de la actividad (cadencia, forma de escribir, reacción a los errores) que permiten estimar si
  detrás hay un agente de IA, un script o una persona

Esta página describe lo que la fuente puede capturar una vez expuesta. Lo publicado hasta ahora procede
de pruebas propias en el laboratorio ([origen de los datos](../../README.md#estado-y-origen-de-los-datos)).

## Qué no captura

| Límite | Motivo |
|---|---|
| Ataques dirigidos y APTs | Un señuelo sin valor aparente no atrae operaciones dirigidas |
| Movimiento lateral en entornos Windows o Active Directory | Fuera del perfil desplegado |
| Comportamiento del malware en ejecución | Los honeypots emulan el servicio o, en Redis, cortan las órdenes peligrosas: los comandos se registran y las cargas se capturan, pero no llegan a ejecutarse. No se observa la comunicación con el servidor de mando, el cifrado de ficheros ni la propagación |
| Uso prolongado de un modelo de IA ajeno | El señuelo contesta con reglas, no con un modelo. Se registra para qué se quería usar, no lo que se habría hecho con él |
| Operadores humanos cuidadosos | Un analista atento puede identificar el entorno y retirarse |
| Tráfico contra servicios no desplegados | La superficie expuesta condiciona por completo lo observado |

## Qué significa «no se ejecuta»

El atacante sí intenta ejecutar. Lo que no ocurre es que su código llegue a correr en el servidor.

Ante una secuencia como descargar un fichero, darle permisos y lanzarlo, el sensor registra los
tres comandos en orden, guarda el fichero descargado con su hash y responde como si se hubiera
ejecutado. No hay ningún proceso corriendo: el sensor emula una shell.

La consecuencia es que se captura la intención completa —qué quiso hacer, con qué herramienta y de
dónde la trajo— y el artefacto, pero no su comportamiento en ejecución. Eso basta para los
requisitos PIR-1 a PIR-4 y PIR-6, y es precisamente lo que mantiene el servidor bajo control.

## Sesgos conocidos

**Sobrerrepresentación de la automatización.** Los bots no verifican el entorno; los humanos sí. Lo
observado tiende hacia lo automatizado.

**Dependencia de la superficie expuesta.** Los resultados describen lo que le ocurre a este perfil
de servidor, no a internet en su conjunto.

**Geolocalización.** El país asociado a una dirección IP indica dónde está alojada la máquina, no
la nacionalidad ni la ubicación de quien la opera. Muchas son sistemas comprometidos de terceros.

**Evento no equivale a atacante.** Una sola dirección puede generar miles de eventos. Las cifras se
publican indicando siempre la unidad: eventos, sesiones, direcciones o conjuntos de comportamiento.

## Sobre la atribución

Este proyecto no atribuye actividad a actores ni a grupos. Agrupa campañas por comportamiento
observado.

Cuando un conjunto de actividad coincide con una familia documentada públicamente, se cita la
fuente y se indica el nivel de confianza, sin presentarlo como conclusión propia.

El panel sí estima **qué tipo de autor** hay detrás de cada ataque: un agente de IA, un script o una
persona. Es una clasificación del comportamiento, no de la identidad: no dice quién ataca ni para quién
trabaja ([autoría](../06-panel/06-autoria.md)).
