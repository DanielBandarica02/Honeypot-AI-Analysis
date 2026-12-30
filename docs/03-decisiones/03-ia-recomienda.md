# El modelo analiza, no actúa

## El problema

La entrada de este sistema la escribe el adversario. Los comandos registrados, las cabeceras de
las peticiones y los nombres de los ficheros son texto bajo control de quien ataca. Cualquier
componente que lea ese texto y pueda actuar sobre el mundo es un objetivo.

## Qué se decidió

El modelo produce exclusivamente documentos estructurados con su análisis. No ejecuta comandos, no
modifica configuración, no consulta libremente el almacén de datos y no publica nada.

Entre su salida y cualquier efecto hay dos barreras: una validación automática que comprueba el
formato, las técnicas, los indicadores y las pruebas citadas
([defensas](../07-ai-security/02-defensas.md#después-del-modelo)), y la aprobación de una persona en
el panel ([revisión humana](../06-panel/03-revision-humana.md)).

El historial y los casos parecidos que necesita el tercer nivel los busca el código, con consultas
fijas, y se los entrega ya resueltos: el modelo ni las elige ni las escribe.

El [asistente del panel](../06-panel/02-asistente.md) es el único sitio donde un modelo elige una
consulta, y solo puede hacerlo de una lista cerrada. No existe ninguna que acepte una consulta escrita
por él: no es una instrucción que pueda saltarse, es que esa vía no existe.

## Qué se descartó

**Permitir acciones acotadas**, como marcar casos automáticamente. Añade superficie de ataque sin
ahorrar trabajo real a esta escala.

**Dar acceso directo al almacén de datos.** Convierte cualquier inyección en una consulta
arbitraria contra los datos propios.

## Qué implica

A favor: una inyección exitosa produce, como máximo, un análisis erróneo que la validación o la
revisión detectan. No produce una acción.

En contra: todo pasa por revisión humana, lo que limita el volumen diario. Aceptable, porque el
cuello de botella real es la capacidad de análisis, no la de publicación.
