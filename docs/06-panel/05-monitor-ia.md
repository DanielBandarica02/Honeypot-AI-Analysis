# Monitor IA

> **En resumen.** Si una IA hace el triaje, hay que poder vigilarla igual que se vigila un
> servidor. El monitor enseña cuánto trabaja el modelo, cuánto tarda, cuánto se acerca a su
> límite de contexto, cuándo falla y, sobre todo, cuántas veces las reglas del motor tuvieron que
> corregirlo. Solo usa cifras: el panel nunca ve los prompts ni las respuestas.

![Monitor de la IA](../../screenshots/06-panel/monitor-ia.png)

*Captura con datos de ejemplo: el motor todavía no publica esta telemetría.*

## Qué se ve

| Bloque | Qué muestra | Para qué sirve |
|---|---|---|
| Cifras principales | Llamadas, tasa de error, latencia p95, tok/s, tokens procesados y contexto máximo usado | Saber de un vistazo si el modelo está sano |
| Llamadas al modelo | Llamadas por intervalo, apiladas por rol, con los errores marcados | Ver picos de carga y si los errores coinciden con ellos |
| Resolución de las sesiones | Cuántas sesiones pasaron por los cuatro roles, cuántas se sumaron a un caso por huella, cuántas cerró el L1 y cuántas se cerraron sin IA | Comprobar que la IA solo se usa donde aporta |
| Latencia | Mediana y percentil 95 por intervalo | Detectar que el modelo se ralentiza antes de que se note en la cola |
| Velocidad | Tokens por segundo | Saber si el hardware rinde lo esperado |
| Cola | Elementos en espera por intervalo | Saber si el motor absorbe la carga |
| Rendimiento por rol | Llamadas, errores, reintentos, tokens medios, contexto máximo, latencia y velocidad de cada rol | Ajustar los presupuestos de contexto de cada rol |
| Salvaguardas | Veces que el código corrigió o frenó al modelo | Medir cuánto hay que desconfiar de la IA |
| Errores recientes | Qué falló, en qué rol y con qué elemento | Investigar un fallo concreto |

## Las salvaguardas

El motor no se fía de lo que devuelve el modelo. Cada vez que una regla interviene, queda
contado:

| Salvaguarda | Qué pasó |
|---|---|
| Intento de manipular la IA | El texto del atacante traía instrucciones para el modelo; se marca y se ignora |
| Suelo de severidad | El modelo quiso bajar la severidad que fijan las reglas y no se le dejó |
| Técnica ATT&CK inexistente | Una técnica que no existe en el catálogo se descartó |
| Cita sin prueba | Un rol citó una prueba que no existe: posible alucinación |
| Respuesta fuera de esquema | El JSON no era válido; se repitió con el error en el prompt |
| Recorte de contexto | La sesión no cabía; se recortó y se repitió |

Si estas cifras suben de golpe tras cambiar de modelo o de prompts, el cambio ha empeorado algo
aunque los casos sigan saliendo.

## El estimador

El motor calcula cuántos tokens ocupará cada prompt antes de enviarlo, para no pasarse del
contexto. La columna **Estimador** compara esa estimación con lo que cuenta el servidor del
modelo. Por encima de 1 es una estimación prudente; si bajara de 1, el motor estaría enviando
prompts que podrían no caber.

## De dónde salen las cifras

El motor publica un documento por cada llamada al modelo (rol, tokens, duración, resultado), uno
por cada sesión que sale de la cola (por qué camino salió y qué salvaguardas saltaron) y un
latido cada cinco minutos con el estado de la cola. Ninguno lleva texto del atacante ni del
modelo, así que el monitor no es una vía para filtrar datos ni para inyectar nada.
