# Normalización

> **En resumen.** Vector lee el archivo de Wazuh, se queda con los eventos de los honeypots y los
> traduce al esquema común que usan el motor y el panel. Cada evento recibe un identificador fijo
> calculado de su contenido, así que leerlo dos veces no lo duplica, y lo que no se puede traducir
> se aparta en vez de indexarse a medias.

## Qué hace

```text
archivo de Wazuh → solo honeypots → traducción al esquema común → índice del día en el indexer
                                          ↓
                                  fichero de descartados
```

| Paso | Detalle |
|---|---|
| Lectura | El archivo diario del manager, siguiendo su rotación |
| Filtro | Solo los eventos de los cuatro honeypots; el resto del archivo se ignora |
| Traducción | Desde el evento original que guarda Wazuh, no desde los campos que extrae, para conservar los tipos exactos |
| Identificador | SHA-256 del sensor y la línea original: el mismo evento da siempre el mismo identificador |
| Escritura | Un índice por día, con un esquema estricto: un campo no previsto se rechaza |

## Un esquema para todos los sensores

Cada honeypot registra a su manera. Tras la normalización, el origen, la sesión, las credenciales,
el comando o la petición web están siempre en los mismos campos, venga del sensor que venga. El
motor y el panel solo conocen ese esquema
([el panel](../06-panel/01-panel.md#de-dónde-salen-los-datos)).

## Probado contra una referencia

La traducción existe dos veces: en Python, como referencia, y en VRL, el lenguaje de Vector, que
es la que corre. Antes de ponerla en marcha se pasaron por las dos los registros del laboratorio, con
tráfico de prueba propio, envueltos como los guarda Wazuh:

| Prueba | Resultado |
|---|---|
| 1.096 líneas de registro | 1.053 eventos, idénticos campo a campo a los de la referencia; el resto era ruido descartado a propósito |
| Esquema estricto | Todos válidos |
| Identificadores | Todos distintos |
| 15 eventos del señuelo de IA y de vulnerabilidades recientes | Los 15, idénticos en las dos, cada uno con su identificador |
| 530 eventos, al añadir los datos de [autoría](../06-panel/06-autoria.md) el 31 de diciembre de 2026 | Los 530, idénticos en las dos. Después se instaló y se comprobó con eventos de prueba en vivo |
| 666 eventos, al añadir el tipo de credencial de cada [acceso](../03-decisiones/05-politica-de-acceso.md#qué-queda-registrado) el 1 de enero de 2027 | Los 666, idénticos en las dos. Instalado el mismo día |
| Casos límite | Horas en tres formatos de zona horaria, URLs dentro de comandos, credenciales en lote, réplica maliciosa de Redis |

## Cuando algo falla

| Situación | Qué hace Vector |
|---|---|
| El indexer no responde | Guarda los eventos en un búfer en disco de 512 MB y reintenta sin límite |
| Un evento no se puede traducir | Lo escribe en un fichero de descartados con el motivo; nunca indexa un evento a medias |
| Vector se reinicia | Sigue por donde iba; si relee algo, el identificador fijo evita duplicados |

## Permisos y retención

- Vector usa un usuario que **solo puede crear y escribir** los índices de eventos: no lee ni
  borra nada. Su contraseña está en un fichero que solo pueden leer root y el propio Vector.
- Los eventos se conservan **365 días** y las alertas de Wazuh **90 días**. Una política del
  indexer borra los índices antiguos sola, para que el disco del contenedor no se llene.
