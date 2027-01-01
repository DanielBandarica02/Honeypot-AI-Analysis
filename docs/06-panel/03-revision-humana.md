# Revisión humana

> **En resumen.** El motor de triaje propone; una persona decide. Cada caso muestra lo que
> concluyó cada rol y en qué pruebas se apoya, la cronología completa de la sesión y un
> historial sellado que no se puede alterar sin que se note. Se cierra solo cuando alguien lo
> aprueba o lo descarta. Los informes siguen un flujo de borrador, revisión, aprobación y
> publicación, y nada sale sin pasar por él. El que no sirve se descarta.

![Revisar un caso y aprobar un informe](../../screenshots/06-panel/panel-recorrido.gif)

*Recorrido con datos de ejemplo, no con ataques reales.*

## Casos

![Lista de casos con severidad y prioridad](../../screenshots/06-panel/casos.png)

*Datos de ejemplo.*

La lista separa los casos pendientes de los ya cerrados, se filtra por severidad y sensor, y admite
búsquedas por caso, IP o técnica. Cada caso lleva una **prioridad** propuesta por el SOC Lead:
*requiere analista*, *revisión recomendada* o *probable ruido*. Esa propuesta tiene un mínimo que la IA
no decide: un caso grave, con un cebo usado o con un intento de manipulación siempre requiere analista.
La severidad la fijan reglas y la IA no puede bajarla. La columna **Autor** indica si el ataque parece obra
de un agente de IA, un script o una persona.

La ficha de un caso tiene cuatro pestañas: análisis, autoría, cronología e historial. A su lado quedan siempre
a la vista la decisión, las técnicas de ATT&CK y ATLAS con su nombre y las direcciones IP.

### Análisis

![Análisis de un caso con las pruebas citadas por cada rol](../../screenshots/06-panel/caso.png)

*Caso del motor en el laboratorio, con tráfico de prueba propio. La contraseña, la IP y el dominio están tapados.*

| Rol | Qué aporta |
|---|---|
| L1 · triaje | Qué ha pasado, en una frase |
| L2 · análisis | Qué se ve en los datos que lo sostiene |
| L3 · correlación | Con qué otros casos o infraestructura coincide |
| SOC Lead · veredicto | La clasificación final propuesta |

El veredicto encabeza la ficha y el razonamiento de cada rol lo sigue. Junto a cada afirmación
aparecen las **pruebas en las que se apoya** (E1, E2…), y al pulsar una se resalta en la tabla
inferior, con su momento, su sensor y su descripción. El modelo solo elige la referencia: el momento, el
evento y la descripción los pone el código.

Cada prueba apunta a un evento real. Al abrir el caso, el panel comprueba que todas siguen
existiendo en los eventos; no se fía de lo que guardó el motor. Si un rol cita una prueba que no
existe, la cita sale en rojo y el caso lo advierte: es la forma de detectar una alucinación del
modelo antes de aprobar nada.

La persona que revisa puede **aprobar el veredicto** o **descartarlo**, con una nota opcional.
Un caso ya revisado no se puede volver a cerrar. Si dos personas, o dos pestañas, intentan
revisar el mismo caso a la vez, la segunda recibe un aviso en lugar de sobrescribir a la primera.

### Autoría

![Autoría estimada de un caso, con sus evidencias](../../screenshots/06-panel/caso-autoria.png)

*Datos de ejemplo.*

Quién parece estar detrás, con qué confianza y qué evidencias lo sostienen. Es un dato de contexto: lo
calcula el panel, no el modelo, y no cambia la severidad ni la prioridad. Cómo se decide está en
[Autoría](06-autoria.md).

### Cronología

![Cronología de la sesión con las pruebas marcadas](../../screenshots/06-panel/caso-cronologia.png)

*Dos sesiones de los datos de ejemplo.*

Todos los eventos del caso en orden, sesión a sesión: conexión, contraseñas probadas (las
ráfagas se agrupan en una línea), acceso, comandos, descargas y cierre. Los eventos que el motor
usó como prueba van marcados.

### Historial

![Historial sellado del caso](../../screenshots/06-panel/caso-historial.png)

*Datos de ejemplo.*

Quién hizo qué y cuándo, desde que se propone hasta que se aprueba, se descarta o se edita. Cada
entrada lleva un **sello** calculado sobre la anterior con una clave que no está en la base de datos. Si
alguien cambia, borra o reordena una entrada directamente en la base de datos, la cadena
deja de cuadrar y el panel lo dice.

## Informes

![Informes y su flujo](../../screenshots/06-panel/informes.png)

*Informes de ejemplo.*

```text
borrador  →  en revisión  →  aprobado  →  publicado
               ↓
           borrador

borrador o en revisión  →  descartado
```

- **El texto solo se edita en borrador.** Lo que se revisa y se aprueba es exactamente lo que se
  publica. Para cambiar algo de un informe en revisión hay que devolverlo a borrador.
- **La aprobación queda firmada** con el nombre de quien aprueba y la fecha, y sellada en el
  historial del informe.
- **No hay atajos.** Un informe no puede pasar de borrador a publicado, ni volver atrás desde
  publicado.
- **Descartar es definitivo.** El informe queda como constancia, con el motivo en su historial. La
  campaña no se queda sin informe: si aparecen casos nuevos, el motor escribe otro con otro número.

## Lo que se descarta deja de contar

El motor lee cada dos minutos lo que una persona ha descartado. Un caso descartado ya no entra en los
informes, ni en la lista de indicadores, ni en los casos parecidos que se le enseñan al modelo. Sin
eso, el error de un análisis malo se repetiría en los siguientes aunque alguien lo hubiera rechazado.

![Actividad observada en los casos de un informe](../../screenshots/06-panel/informe-actividad.png)

*Datos de ejemplo.*

La pestaña **Actividad observada** reúne la actividad registrada en los casos del informe: comandos SSH,
descargas con su hash, órdenes de Redis, peticiones web y prompts, con cuántas veces, desde cuántas
IPs y entre qué fechas. Sale de los eventos, no del texto aprobado, así que sirve para comprobar
que lo que dice el informe se sostiene.

![Editor de borradores con vista previa](../../screenshots/06-panel/informe-editor.png)

*Regla de ejemplo.*

El borrador se edita en Markdown con vista previa. Ese texto, igual que todo lo que muestra el
panel, se pinta sin interpretar HTML.

## Exportar

Cada informe se descarga en Markdown o se exporta a PDF desde el navegador, con una hoja de
impresión propia que incluye solo el documento: ni la interfaz ni las demás pestañas.

<img src="../../screenshots/06-panel/informe-pdf.png" alt="Informe exportado a PDF" width="560">

*Informe de ejemplo.*

Un informe que todavía no está aprobado sale con la marca **«no aprobado, no distribuir»**: un
PDF puede circular sin su contexto, y la marca viaja con él.
