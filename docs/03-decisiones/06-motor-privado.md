# El motor de triaje no se publica

## El problema

El análisis lo hacen un motor de triaje y un panel propios, desarrollados antes de este proyecto y
reutilizados aquí. Su código no se va a publicar. Pero un componente que se describe sin poder
verse corre el riesgo de leerse como una afirmación sin respaldo.

## Qué se decidió

Documentar el motor y el panel por lo que hacen, no por cómo están hechos.

| Se documenta | No se documenta |
|---|---|
| Su lugar en la arquitectura y con qué se comunican | El código |
| Los cuatro roles y qué recibe cada uno | Los prompts |
| Los principios que los gobiernan | Los esquemas internos |
| Sus resultados: informes, reglas, métricas y capturas del panel | La configuración |

Los principios están en [El modelo analiza, no actúa](03-ia-recomienda.md) y en
[Las reglas críticas viven en el código](04-guardarrailes.md). Lo que demuestra que el motor
funciona son sus resultados publicados.

## Qué se descartó

**Publicar el código.** Es un desarrollo propio anterior al proyecto, que se mantiene privado.

**Dejarlo fuera de la documentación.** Sin él no se entiende de dónde salen los informes ni dónde
se aplican los guardarraíles.

## Qué implica

A favor: los prompts exactos no quedan a disposición de quien escribe la entrada del sistema. La
seguridad no depende de ese secreto, porque los guardarraíles funcionan igual aunque se conozcan,
pero no hay motivo para facilitar el trabajo a quien intente una inyección.

En contra: un tercero no puede reproducir el análisis. La credibilidad del motor descansa en sus
resultados.
