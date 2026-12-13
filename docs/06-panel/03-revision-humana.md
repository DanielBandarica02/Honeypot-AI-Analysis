# Revisión humana

> **En resumen.** El motor de triaje propone; una persona decide. Cada caso muestra lo que
> concluyó cada rol y en qué pruebas se apoya, la cronología completa de la sesión y un
> historial sellado que no se puede alterar sin que se note. Se cierra solo cuando alguien lo
> aprueba o lo descarta. Los informes siguen un flujo de borrador, revisión, aprobación y
> publicación, y nada sale sin pasar por él.

![Revisar un caso y aprobar un informe](../../screenshots/06-panel/panel-recorrido.gif)

## Casos

![Lista de casos con severidad y prioridad](../../screenshots/06-panel/casos.png)

La lista ordena lo pendiente y añade una **prioridad** propuesta por el SOC Lead: *necesita una
persona*, *merece revisión* o *probablemente ruido*. La severidad, en cambio, la fijan reglas y
la IA no puede bajarla.

Cada caso se abre en cuatro pestañas.

### Análisis

![Análisis de un caso con las pruebas citadas por cada rol](../../screenshots/06-panel/caso.png)

| Rol | Qué aporta |
|---|---|
| L1 · triaje | Qué ha pasado, en una frase |
| L2 · análisis | Qué se ve en los datos que lo sostiene |
| L3 · correlación | Con qué otros casos o infraestructura coincide |
| SOC Lead · veredicto | La clasificación final propuesta |

Debajo de cada rol aparecen las **pruebas en las que se apoya** (E1, E2…). Cada una apunta a un
evento real. Si un rol cita una prueba que no existe, la cita sale en rojo y el caso avisa: es la
forma de cazar una alucinación del modelo antes de aprobar nada.

La persona que revisa puede **aprobar el veredicto** o **descartarlo**, con una nota opcional.
Un caso ya revisado no se puede volver a cerrar. Si dos personas, o dos pestañas, intentan
revisar el mismo caso a la vez, la segunda recibe un aviso en lugar de sobrescribir a la primera.

### Cronología

![Cronología de la sesión con las pruebas marcadas](../../screenshots/06-panel/caso-cronologia.png)

Todos los eventos del caso en orden, sesión a sesión: conexión, contraseñas probadas (las
ráfagas se agrupan en una línea), acceso, comandos, descargas y cierre. Los eventos que el motor
usó como prueba van marcados.

### Pruebas

![Pruebas del caso comprobadas contra los eventos](../../screenshots/06-panel/caso-pruebas.png)

La lista de pruebas con su momento y su sensor. El panel comprueba al abrir el caso que cada una
sigue existiendo en los eventos; no se fía de lo que guardó el motor.

### Historial

![Historial sellado del caso](../../screenshots/06-panel/caso-historial.png)

Quién hizo qué y cuándo: el motor al proponer, y cada persona al aprobar, descartar o editar.
Cada entrada lleva un **sello** calculado sobre la anterior con una clave que solo tiene el
panel. Si alguien cambia, borra o reordena una entrada directamente en la base de datos, la
cadena deja de cuadrar y el panel lo dice.

## Informes

![Informes y su flujo](../../screenshots/06-panel/informes.png)

```text
borrador  →  en revisión  →  aprobado  →  publicado
               ↓
           borrador
```

- **El texto solo se edita en borrador.** Lo que se revisa y se aprueba es exactamente lo que se
  publica. Para cambiar algo de un informe en revisión hay que devolverlo a borrador.
- **La aprobación queda firmada** con el nombre de quien aprueba y la fecha, y sellada en el
  historial del informe.
- **No hay atajos.** Un informe no puede pasar de borrador a publicado, ni volver atrás desde
  publicado.

Debajo del texto, **«Qué hicieron los atacantes»** reúne la actividad real de los casos del
informe: comandos SSH, descargas con su hash, órdenes de Redis, peticiones web y prompts, con
cuántas veces, desde cuántas IPs y entre qué fechas. Sale de los eventos, no del texto aprobado,
así que sirve para comprobar que lo que dice el informe se sostiene.

![Editor de borradores con vista previa](../../screenshots/06-panel/informe-editor.png)

El borrador se edita en Markdown con vista previa. Ese texto, igual que todo lo que muestra el
panel, se pinta sin interpretar HTML.

## Exportar

Cada informe se descarga en Markdown o se exporta a PDF desde el navegador, con una hoja de
impresión propia que deja fuera la interfaz.

<img src="../../screenshots/06-panel/informe-pdf.png" alt="Informe exportado a PDF" width="560">

Un informe que todavía no está aprobado sale con la marca **«no aprobado, no distribuir»**: un
PDF puede circular sin su contexto, y la marca viaja con él.
