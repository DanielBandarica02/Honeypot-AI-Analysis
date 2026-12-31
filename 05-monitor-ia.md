# Monitor IA

> **En resumen.** Si una IA hace el triaje, hay que poder vigilarla igual que se vigila un
> servidor. El monitor enseña cuánto trabaja el modelo, cuánto tarda, cuánto se acerca a su
> límite de contexto, cuándo falla y, sobre todo, cuántas veces las reglas del motor tuvieron que
> corregirlo. Trabaja con cifras: al monitor no llegan ni los prompts ni las respuestas del motor.

![Monitor de la IA](../../screenshots/06-panel/monitor-ia.png)

*Siete días del motor en el laboratorio, hasta el 1 de enero de 2027, con tráfico de prueba propio. En ese
periodo se cambió de modelo, por eso aparecen dos. La velocidad, 154,7 tokens por segundo, es la del
modelo nuevo: se empezó a medir la tarde del cambio y por eso su gráfica solo tiene un punto. La cola del
final son pruebas del 31 de diciembre, en espera porque el modelo estaba apagado.*

## Qué se ve

| Bloque | Qué muestra | Para qué sirve |
|---|---|---|
| Cifras principales | Llamadas, tasa de error, latencia p95, tok/s, tokens procesados y contexto máximo usado | Saber de un vistazo si el modelo está sano |
| Llamadas al modelo | Llamadas por intervalo, apiladas por rol, con los errores marcados | Ver picos de carga y si los errores coinciden con ellos |
| Resolución de las sesiones | Cuántas sesiones pasaron por los cuatro roles, cuántas se sumaron a un caso por huella, cuántas se cerraron sin IA por ser de severidad baja y cuántos informes se redactaron | Comprobar que la IA solo se usa donde aporta |
| Latencia | Mediana y percentil 95 por intervalo | Detectar que el modelo se ralentiza antes de que se note en la cola |
| Velocidad | Tokens por segundo al escribir la respuesta, medidos por el servidor del modelo | Saber si el hardware rinde lo esperado |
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
| Técnica ATT&CK descartada | La técnica no existe en el catálogo, o nada en la sesión la sostiene |
| Cita sin prueba | Un rol citó una prueba que no existe: posible alucinación |
| Respuesta fuera de esquema | El JSON no era válido; se repitió el análisis |
| Recorte de contexto | La sesión no cabía entera; se quedaron fuera las líneas menos relevantes |

Si estas cifras suben de golpe tras cambiar de modelo o de prompts, el cambio ha empeorado algo
aunque los casos sigan saliendo.

## El estimador

El motor calcula cuántos tokens ocupará cada prompt antes de enviarlo, para no pasarse del
contexto. La columna **Estimador** compara esa estimación con lo que cuenta el servidor del
modelo. Por encima de 1 es una estimación prudente; por debajo se queda corta y hay que recalibrarla,
algo habitual al cambiar de modelo. No rompe nada mientras tanto: el motor se limita a 16.384 tokens por
petición y el modelo actual admite 131.072.

## De dónde salen las cifras

El motor publica un documento por cada llamada al modelo (rol, tokens, duración, resultado), uno
por cada sesión que sale de la cola (por qué camino salió y qué salvaguardas saltaron) y un
latido cada minuto con el estado de la cola. Lo hace un flujo aparte del triaje: si falla, los casos
siguen saliendo. El indicador de motor activo depende del último ciclo del propio triaje, no de ese
envío; si el triaje se para, el panel lo dice.

Las cifras no llevan texto del atacante ni del modelo. La excepción es el mensaje de un fallo, que
puede citar un fragmento de lo que se rechazó: va recortado y el panel lo muestra como texto.

La velocidad y la latencia miden cosas distintas. La velocidad cuenta solo mientras el modelo escribe; la
latencia, la llamada entera, con la lectura de la petición. De los informes se conocen los tokens, pero no
la duración ni sus fallos.
