# Puesta en producción

> **En resumen.** El sistema se construye y se prueba en un laboratorio, con ataques propios. Abrir los
> señuelos a internet es otra cosa: quien ataca ya no es de confianza, y podría aprovechar el servidor para
> atacar a otros. Aquí se explica qué cambia, qué tiene que cumplirse para abrir, qué se vigila los primeros
> días y qué se publica con un mes de ataques reales.

**Los datos de ataques reales se publican solo en esta sección.** Las cifras y capturas de las demás son de
pruebas de laboratorio o de datos de ejemplo, y cada una lo indica.

## Qué cambia respecto al laboratorio

| | Laboratorio | Producción |
|---|---|---|
| Dónde están los señuelos | En una réplica local del servidor | En un servidor alquilado, con dirección pública |
| Quién ataca | Pruebas propias, conocidas de antemano | Cualquiera |
| Cuánto llega | Cientos de eventos al día, todos propios | Es una de las cosas que se miden |
| Certificado de la web | Autofirmado | Emitido por una autoridad reconocida |
| Contraseñas débiles del señuelo | Las de las pruebas, que se han usado muchas veces | Nuevas |
| Colector, motor y panel | En casa | En casa, sin cambios: solo cambia el extremo del túnel |

Lo que se instala es lo mismo que se ha probado. El servidor se construye desde el código, no se copia la
máquina del laboratorio.

## Antes de abrir

Ningún puerto se abre hasta que todo esto se cumple en el servidor definitivo. Haberlo comprobado en el
laboratorio no cuenta, porque la red y el proveedor son otros.

| Condición | Cómo se comprueba |
|---|---|
| Ningún señuelo puede atacar a terceros | Intentos de conexión desde dentro de cada contenedor ([contención](../04-honeypots/05-contencion.md#comprobado-desde-dentro)) |
| Desde el servidor no se llega a casa | Solo responden los puertos del agente, al otro lado del [túnel](../05-ingesta/03-tunel.md) |
| La administración del servidor no está a la vista | Acceso solo con clave, por un camino distinto del que ven los atacantes |
| El señuelo es creíble desde fuera | Las 220 comprobaciones de [realismo](../04-honeypots/06-realismo.md), lanzadas desde otra red |
| El proveedor encaja con la historia | La dirección pública y lo que cuenta el servidor de sí mismo apuntan al mismo sitio |
| No quedan contraseñas de las pruebas | Cambiadas las del señuelo y las de administración |
| Un ataque llega hasta el final | Un ataque de prueba termina en un caso en el panel |

## Cómo se abre

1. **Construir.** El servidor descarga lo que necesita, con los señuelos cerrados.
2. **Cambiar a modo exposición.** Desde ese momento deja de poder descargar y los señuelos pasan a ser
   visibles ([los dos modos](../04-honeypots/05-contencion.md#dos-modos-de-funcionamiento)).
3. **Repetir las comprobaciones** de la tabla anterior desde fuera.
4. **Anotar la fecha y la hora.** Es el punto de partida de todas las cifras: lo que tarda en llegar el
   primer escaneo, el primer acceso o el primer prompt se mide desde ahí.

Los datos del laboratorio no se mezclan con los de producción: los casos de las pruebas se archivan antes
de abrir. Ninguna cifra publicada como real incluye eventos anteriores a esa hora ni ataques propios.

## Qué se vigila los primeros días

| Pregunta | Qué se mira | Si algo va mal |
|---|---|---|
| ¿Sale algo que no debería? | Conexiones salientes de los señuelos | Se cierra primero y se investiga después |
| ¿Entran los atacantes? | Entre 5 y 30 sesiones con acceso al día ([política de acceso](../03-decisiones/05-politica-de-acceso.md#cómo-se-ajusta)) | Se ajusta una sola vez, a las 72 horas |
| ¿Se creen el señuelo? | Más de la mitad de quienes entran ejecutan órdenes | Se busca qué lo delata |
| ¿Da abasto el motor? | Tamaño de la cola y elementos atascados | Se analiza primero lo grave; lo demás espera |
| ¿Acierta el motor? | Casos aprobados y descartados por una persona | Se revisan las reglas o las instrucciones del modelo |
| ¿Quién hay detrás? | Reparto entre agentes de IA, scripts y personas, y cuántos quedan sin determinar ([autoría](../06-panel/06-autoria.md)) | Se revisan las evidencias a mano y se recalibra la clasificación |
| ¿Intentan manipular a la IA? | Casos con aviso de manipulación | Se añaden a las [pruebas adversarias](../07-ai-security/03-pruebas-adversarias.md) |

## Qué se publica

El análisis cubre un mes completo desde la apertura y se publica al cerrarlo. Cada
[requisito de inteligencia](../01-concepto/01-pirs.md) termina en un producto, y solo se publica con datos
suficientes para sostenerlo:

| Requisito | Producto |
|---|---|
| PIR-1 · Qué hacen tras entrar por SSH | Informe de campaña y reglas de persistencia en Linux |
| PIR-2 · Cuánto tarda en llegar un exploit web | Cronología de explotación y reglas para servidores web |
| PIR-3 · Qué credenciales circulan | Análisis de tendencias, sin publicar pares completos |
| PIR-4 · Cómo se despliega la minería | Informe de campaña y reglas de detección |
| PIR-5 · Si atacan a la IA que lee los registros | Informe de seguridad del agente, con lo observado fuera del laboratorio |
| PIR-6 · Qué buscan en un servidor de IA abierto | Análisis del abuso y reglas sobre los registros de su API |

Todos siguen el mismo camino: el motor propone un borrador, una persona lo revisa y lo aprueba
([revisión humana](../06-panel/03-revision-humana.md)), y solo entonces sale, con los indicadores
neutralizados y sin direcciones completas de terceros
([política de datos](../01-concepto/03-politica-de-datos.md#publicación)).

A esos productos se suma el reparto por [tipo de autor](../06-panel/06-autoria.md): qué parte de la
actividad procede de agentes de IA, de scripts y de personas, con su nivel de confianza.

Que algo no aparezca también es un resultado. Si en ese mes nadie intenta manipular al agente, se
publica así.
