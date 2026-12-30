# Las reglas críticas viven en el código

## El problema

Es tentador escribir las reglas que no pueden fallar como instrucciones al modelo: «nunca
descartes una sesión con persistencia». Pero una instrucción en el prompt compite con el resto del
texto del prompt, incluido el que escribió el atacante, y su cumplimiento no es verificable.

## Qué se decidió

Las reglas críticas se implementan en código, **antes y después** del modelo, y tienen pruebas
propias. La severidad se fija al encolar la sesión; el resto se comprueba sobre la respuesta.

- La severidad la fijan reglas. El modelo puede proponer subirla, nunca bajarla.
- Solo se cierra sin análisis lo de severidad baja. Una sesión con acceso y órdenes, un ataque a una
  vulnerabilidad reciente reconocida o un intento de manipular a la IA nunca se quedan en ese nivel.
- Toda sesión que llega al modelo pasa por los cuatro roles y acaba en una persona. El primer nivel no
  puede cerrarla.
- Un caso grave, con un cebo usado o con un intento de manipulación siempre requiere analista, diga lo
  que diga el modelo.
- Una respuesta vacía o con un formato incorrecto nunca equivale a «sin hallazgos»: se repite y, si
  sigue fallando, queda a la vista de una persona. Nunca se da por cerrada.

La lista completa de comprobaciones está en [Defensas del agente](../07-ai-security/02-defensas.md).

## Qué se descartó

**Reglas en el prompt.** No verificables y vulnerables al propio texto que analizan.

**Confiar en la confianza declarada por el modelo.** Es una salida del modelo, no una medida
independiente. Se registra y se compara con la realidad, pero no decide nada por sí sola.

## Qué implica

A favor: las reglas críticas son auditables, versionadas y comprobables con pruebas automáticas.
El comportamiento no cambia al cambiar de modelo.

En contra: más casos llegan a revisión de los que serían estrictamente necesarios. Es el sentido
de un diseño que falla hacia el lado seguro.
