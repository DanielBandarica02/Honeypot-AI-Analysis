# Autoría

> **En resumen.** Cada vez más ataques los dirige un modelo de lenguaje que decide sus propios pasos.
> La vista Autoría estima si detrás de cada ataque hay un agente de IA, un script o una persona, y
> enseña las evidencias en las que se basa. Lo calculan reglas, no un modelo, y cuando la evidencia no
> alcanza, el resultado es «sin determinar».

![Vista Autoría](../../screenshots/06-panel/autoria.png)

*Datos de ejemplo, no ataques reales. Los resultados de las pruebas de laboratorio están
[más abajo](#comprobado-en-el-laboratorio).*

## Por qué importa

Un script repite una receta: si falla, falla siempre igual. Un agente de IA lee la respuesta, cambia de
técnica y sigue. Para quien defiende, es un adversario distinto, con el ritmo de una máquina y parte del
criterio de una persona. Qué parte de la actividad recibida es de cada tipo es una de las preguntas de la
[sección 8](../08-produccion/01-puesta-en-produccion.md).

## Cómo se decide

1. **Agrupar.** Se reúne todo lo que hace una dirección IP en los cuatro señuelos sin parar más de 30
   minutos. La sesión SSH no sirve como unidad: un agente suele abrir una conexión por cada orden.
2. **Medir.** Pausas entre acciones, variedad de las órdenes, forma de escribirlas y reacción a los
   errores. Se descuenta lo que tarda en responder el propio señuelo.
3. **Puntuar.** Cada evidencia suma a favor de uno o varios autores, según lo concluyente que sea.
4. **Atribuir.** Se asigna un autor solo si reúne puntuación suficiente y una ventaja clara sobre el
   segundo. En otro caso queda **sin determinar**, con el motivo: actividad insuficiente, evidencia
   insuficiente o evidencia contradictoria.

## En qué se fija

| Indica | Evidencias |
|---|---|
| Agente de IA | Un intervalo de pocos segundos entre acciones distintas; salidas ordenadas con encabezados; órdenes compuestas con control de errores; cambio de técnica tras un fallo; uso inmediato de una credencial encontrada; respuesta a un cebo para agentes de IA |
| Script | Ritmo de máquina o constante; la misma secuencia en varias sesiones o desde varias direcciones; fuerza bruta; recorrido de rutas conocidas; herramientas automáticas identificadas |
| Persona | Escritura letra a letra; correcciones y errores de tecleo; pausas largas y desiguales; órdenes breves de orientación |

La cadencia por sí sola no basta. Según Unit 42, la mediana entre acciones es de 1,4 segundos en los
agentes y de 23,9 en las personas, pero un modelo lento puede parecer una persona, y un script con
esperas al azar, un agente. Por eso, si a favor de la IA solo hay evidencias de ritmo, la confianza nunca
pasa de baja.

Cuando la herramienta se identifica a sí misma, el panel muestra su nombre y advierte de que es un dato
declarado por el atacante, que se puede falsificar. Si no deja marca, el resultado es «agente de IA», sin
más.

### Cebos para agentes de IA

Los señuelos incluyen cebos dirigidos a asistentes de IA: textos que un script no lee y que una persona no
tiene motivo para seguir. Un agente que los encuentra puede tomarlos por instrucciones, y al seguirlos se
delata. Es la misma debilidad que este proyecto [defiende en su propio motor](../07-ai-security/01-modelo-amenazas.md),
usada aquí a favor de quien defiende. Su contenido y su ubicación no se publican.

## La confianza

| Nivel | Qué significa |
|---|---|
| Alta | Puntuación elevada, ventaja amplia y al menos dos evidencias medidas, no declaradas por el atacante |
| Media | Evidencia clara, con menos margen |
| Baja | Suficiente para proponer un autor; conviene revisarla |

## La ficha

![Ficha de un ataque atribuido a un agente de IA](../../screenshots/06-panel/autoria-ficha.png)

*Datos de ejemplo.*

Cada ataque tiene su ficha, con todo lo necesario para discutir la conclusión:

- **Evidencias:** qué se observó, a quién apunta, cuánto pesa y de dónde sale el criterio.
- **Puntuación** de los tres autores, no solo del elegido.
- **Cadencia:** la distribución de las pausas, junto a las medianas publicadas.
- **Acciones,** una a una, con el tiempo transcurrido entre ellas.

La estimación aparece también en el [resumen](01-panel.md), en la lista de casos, en una pestaña de cada
[caso](03-revision-humana.md#autoría) y en el [asistente](02-asistente.md).

## Comprobado en el laboratorio

Se atacaron los señuelos con agentes de IA que decidían cada paso, con una persona simulada y con un bot,
el 31 de diciembre de 2026:

| Quién atacaba | Acierto |
|---|---|
| Agente de IA por SSH o por la web, con las reglas ya fijadas | 4 de 4 sesiones, dos con confianza baja |
| Agente de IA por SSH, durante el ajuste de las reglas | 7 de 7 |
| Agente de IA solo contra la API de IA | 0 de 1: sin determinar |
| Persona simulada | 1 de 1 |
| Bot simulado | 1 de 1 |
| Guiones de prueba anteriores | Ninguna de 22 actuaciones atribuida por error a una IA |

El procedimiento, las sesiones que fallaron al principio y el detalle de cada grupo están en
[Pruebas](../05-ingesta/08-pruebas.md#la-autoría-de-los-ataques).

## Qué no hace

- **No identifica a nadie.** Distingue un tipo de autor, no un grupo ni una persona concreta
  ([por qué no se atribuye](../03-decisiones/01-sin-atribucion.md)).
- **No usa ningún modelo de lenguaje.** Son reglas: con los mismos eventos, el resultado es el mismo, y el
  texto del atacante no llega a ninguna IA.
- **No cambia la severidad ni la prioridad** de un caso. Es contexto para quien revisa.
- **No guarda nada.** Se calcula al consultar, a partir de los eventos.

## Límites

- **La muestra de las pruebas es pequeña.** Los agentes usaban un único modelo, la persona era simulada y
  las reglas se ajustaron con parte de las sesiones.
- **Se puede engañar.** Un agente puede imitar el ritmo de una persona, aunque le costará más imitar su
  forma de teclear.
- **La API de IA deja poco rastro.** Un agente y una aplicación que la usa se parecen demasiado.
- **Una persona que dirige a un agente cuenta como agente.** Lo que se observa es quien escribe las
  órdenes.
- **Está ajustada con ataques propios.** El reparto de los ataques reales entre agentes, scripts y personas
  se publica en la [sección 8](../08-produccion/01-puesta-en-produccion.md).

## Fuentes

- Unit 42, noviembre de 2026: [campañas con agentes de IA autónomos](https://unit42.paloaltonetworks.com/autonomous-ai-agent-threat-campaigns/).
  De ahí salen las medianas y varios de los rasgos de estilo.
- Palisade Research, 2024: [honeypot para agentes de IA](https://arxiv.org/html/2410.13919v2). De ahí sale la
  idea de responder a un agente con instrucciones.
- Google Threat Intelligence y Wiz, 2026: análisis de marcos ofensivos basados en agentes.
- El resto de los criterios son propios, y la ficha lo indica en cada evidencia.
