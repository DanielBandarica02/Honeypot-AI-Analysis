# El motor de triaje no se publica

## El problema

El análisis lo hace un motor de triaje propio, desarrollado antes de este proyecto y reutilizado
aquí, y se supervisa desde un panel también propio. Su código no se va a publicar. Pero un
componente que se describe sin poder verse corre el riesgo de leerse como una afirmación sin
respaldo.

## Qué se decidió

Documentar el motor y el panel por lo que hacen, no por cómo están hechos.

| Se documenta | No se documenta |
|---|---|
| Su lugar en la arquitectura y con qué se comunican | El código |
| Los cuatro roles y qué recibe cada uno | Los prompts |
| Los principios que los gobiernan | Los esquemas internos |
| Sus resultados: informes, reglas, métricas y capturas del panel | La configuración |

Los principios están en [El modelo analiza, no actúa](03-ia-recomienda.md) y en [Las reglas
críticas viven en el código](04-guardarrailes.md). Lo que hace el motor está en
[05-ingesta](../05-ingesta/07-motor.md), con sus [resultados medidos](../05-ingesta/08-pruebas.md), y
el panel en [06-panel](../06-panel/01-panel.md). Lo que demuestra que el motor funciona son esos
resultados.

## Qué se descartó

**Publicar el código.** El motor es un desarrollo propio anterior al proyecto, que se mantiene
privado. El panel sigue el mismo criterio: su API trabaja sobre los esquemas internos del motor.

**Dejarlo fuera de la documentación.** Sin él no se entiende de dónde salen los informes ni dónde
se aplican los guardarraíles.

## Qué implica

A favor: los prompts exactos no quedan a disposición de quien escribe la entrada del sistema. La
seguridad no depende de ese secreto, porque los guardarraíles funcionan igual aunque se conozcan,
pero no hay motivo para facilitar el trabajo a quien intente una inyección.

En contra: un tercero no puede reproducir el análisis. La credibilidad del motor descansa en sus
resultados.
