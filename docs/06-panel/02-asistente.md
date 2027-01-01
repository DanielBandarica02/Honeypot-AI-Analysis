# Asistente

> **En resumen.** El asistente responde en lenguaje natural preguntas como "¿cuántas alertas hay
> hoy?" o "¿ha entrado alguien por SSH?". El modelo local solo traduce la pregunta a una consulta
> de un catálogo cerrado. Nunca ve los resultados: la respuesta se monta con una plantilla. Así el
> texto que escriben los atacantes no llega nunca al modelo.

<img src="../../screenshots/06-panel/asistente.png" alt="Asistente respondiendo tres preguntas" width="360">

*Respuestas sobre datos de ejemplo, no sobre ataques reales.*

## Por qué no un chatbot que lea los datos

La forma habitual de hacer un asistente sobre datos es darle al modelo los resultados y dejar que
redacte. Aquí sería un error. Los resultados son comandos, rutas, agentes de usuario y cuerpos de
petición, y **todo eso lo escribe el atacante**. Si llega al modelo, puede llevar instrucciones
dentro: es la inyección indirecta que el proyecto vigila en [PIR-5](../01-concepto/01-pirs.md).

La solución no es filtrar mejor el texto, sino que el modelo no lo vea.

## Cómo funciona

1. **Elegir.** El modelo recibe solo la pregunta y la lista de consultas permitidas. Lo único que se
   le admite como respuesta es el nombre de una consulta y sus parámetros, o nada si no sabe.
2. **Ejecutar.** La API comprueba esa elección contra el catálogo y rechaza una consulta o un valor
   que no esté en la lista. Si es válida, la ejecuta con un usuario de solo lectura.
3. **Responder.** Cada consulta tiene su plantilla ("En las últimas 24 h hubo 579 intentos en la
   web…", con datos de ejemplo). La web pinta la respuesta como texto, nunca como HTML.

Si el modelo no está disponible, unas reglas por palabras clave hacen la elección. El resto del
camino es el mismo.

## Una tool, un solo paso

Cada consulta del catálogo funciona como una *tool*: tiene nombre, parámetros con valores
permitidos y una descripción. La diferencia con un agente está en qué pasa con el resultado.

| | Agente con tools | Este asistente |
|---|---|---|
| El modelo elige la tool | Sí | Sí |
| El modelo recibe el resultado | Sí, y redacta | **No** |
| Quién redacta la respuesta | El modelo | Una plantilla |
| Llamadas encadenadas | Sí, en bucle | **No**, una sola |

El modelo hace de enrutador: traduce una pregunta a una llamada y ahí termina su papel.

## El catálogo

| Consulta | Responde a |
|---|---|
| Eventos del periodo | Cuántos eventos, IPs, accesos y descargas, y la comparación con el periodo anterior |
| Eventos por sensor | Cómo se reparte la actividad entre SSH, web, Redis y el señuelo de IA |
| Actividad por hora | La serie del gráfico principal |
| IPs más activas | Quién ataca más y contra qué |
| Credenciales más probadas | Qué usuarios y contraseñas se prueban, y cuáles funcionaron |
| Comandos más ejecutados | Qué hacen tras entrar por SSH |
| Accesos por SSH | Quién entró, con qué credenciales y qué hizo |
| Tiempos de acceso | Cuánto se tarda en acertar una contraseña de SSH y con qué tipo de credencial se entra |
| Descargas | Qué ficheros se bajan, de dónde y con qué hash |
| Explotación web | Qué intentan contra WordPress |
| Cadenas de Redis | Sesiones que encadenan pasos de un ataque a Redis |
| Actividad del señuelo de IA | Qué modelos piden, qué buscan con sus prompts y cuáles se repiten |
| Autoría | Cuántos ataques se atribuyen a agentes de IA, a scripts y a personas, y en qué se basa |
| Casos pendientes | Qué falta por revisar, lo más grave primero |
| Estado de los sensores | Si todos siguen enviando datos |

Parámetros: el periodo (1 h, 24 h, 7 días), el sensor y cuántos resultados.

## Qué no puede hacer

- **Consultar algo fuera del catálogo.** Una pregunta que no encaja recibe sugerencias, no una
  consulta improvisada.
- **Escribir.** Usa el usuario de solo lectura; aprobar o descartar solo se hace con los botones
  del panel.
- **Ver los datos.** Por diseño, no por configuración.
