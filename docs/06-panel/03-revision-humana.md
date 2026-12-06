# Revisión humana

> **En resumen.** El motor de triaje propone; una persona decide. En el panel cada caso muestra lo
> que concluyó cada rol y se cierra solo cuando alguien lo aprueba o lo descarta, con su nombre,
> la hora y una nota. Los informes siguen un flujo de borrador, revisión, aprobación y
> publicación, y nada sale sin pasar por él.

![Revisar un caso y aprobar un informe](../../screenshots/06-panel/panel-recorrido.gif)

## Casos

![Detalle de un caso](../../screenshots/06-panel/caso.png)

Cada caso enseña lo que dijo cada rol del motor:

| Rol | Qué aporta |
|---|---|
| L1 · triaje | Qué ha pasado, en una frase |
| L2 · análisis | Qué se ve en los datos que lo sostiene |
| L3 · correlación | Con qué otros casos o infraestructura coincide |
| SOC Lead · veredicto | La clasificación final propuesta |

Debajo están las técnicas de ATT&CK, las IPs, las sesiones y los sensores implicados. La persona
que revisa puede **aprobar el veredicto** o **descartarlo**, con una nota opcional. Queda
registrado quién lo hizo y cuándo.

Un caso ya revisado no se puede volver a cerrar. Si dos personas, o dos pestañas, intentan
revisar el mismo caso a la vez, la segunda recibe un aviso en lugar de sobrescribir a la primera.

## Informes

![Informes y su flujo](../../screenshots/06-panel/informes.png)

```text
borrador  →  en revisión  →  aprobado  →  publicado
               ↓
           borrador
```

- **El texto solo se edita en borrador.** Lo que se revisa y se aprueba es exactamente lo que se
  publica. Para cambiar algo de un informe en revisión hay que devolverlo a borrador.
- **La aprobación queda firmada** con el nombre de quien aprueba y la fecha.
- **No hay atajos.** Un informe no puede pasar de borrador a publicado, ni volver atrás desde
  publicado.

![Editor de borradores con vista previa](../../screenshots/06-panel/informe-editor.png)

El borrador se edita en Markdown con vista previa. Ese texto, igual que todo lo que muestra el
panel, se pinta sin interpretar HTML.

## Exportar

Cada informe se descarga en Markdown o se exporta a PDF desde el navegador, con una hoja de
impresión propia que deja fuera la interfaz.

<img src="../../screenshots/06-panel/informe-pdf.png" alt="Informe exportado a PDF" width="560">

Un informe que todavía no está aprobado sale con la marca **«no aprobado, no distribuir»**: un
PDF puede circular sin su contexto, y la marca viaja con él.
