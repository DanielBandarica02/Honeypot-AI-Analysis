# Política de datos

## Naturaleza de los datos

Los registros contienen direcciones IP, que en la Unión Europea se consideran datos personales.
También contienen credenciales probadas por los atacantes, que pueden proceder de filtraciones
reales de terceros.

Hasta la exposición a internet, los registros solo contienen tráfico de prueba propio. La política se
aplica igualmente desde el laboratorio, para no tener que cambiar nada el día de la apertura.

## Tratamiento

| Aspecto | Decisión |
|---|---|
| Base legal | Interés legítimo en la investigación de seguridad |
| Registros en crudo | 30 días en el colector |
| Alertas de Wazuh | 90 días |
| Eventos normalizados, con la dirección IP de origen | 365 días |
| Casos, indicadores e informes | Sin borrado automático: son el resultado del análisis |
| Datos agregados, sin direcciones IP | Indefinida |
| Muestras capturadas | Solo en el servidor de sensores, sin cifrar; nunca sincronizadas a la red doméstica |
| Forma de escribir cada orden | A los eventos solo se añade la conclusión (letra a letra, de una vez…), no las pulsaciones |
| Credenciales observadas | Se analizan de forma agregada; nunca se publican pares completos asociados a un servicio real |
| Consultas a servicios externos | Solo direcciones y hashes; las muestras nunca se suben a servicios de análisis |
| Análisis con IA | Modelo local: ningún registro se envía a una API externa |
| Panel | Accesible solo desde el propio equipo donde corre |

Los eventos se guardan un año porque las preguntas del proyecto lo necesitan: saber si una campaña
vuelve, o cuánto tarda en llegar un exploit desde que se publica el fallo, exige comparar meses. Las
alertas y los eventos los borra el indexer por su cuenta
([retención en la ingesta](../05-ingesta/05-normalizacion.md#permisos-y-retención)).

## Publicación

- Los indicadores se publican neutralizados y con fecha de validez.
- Toda publicación advierte de que muchas direcciones corresponden a sistemas comprometidos de
  terceros y no al origen real de la actividad.
- Las direcciones completas de terceros no se publican.
- Las muestras de malware no se publican en ningún caso; solo sus hashes.

## Datos de la empresa ficticia

Todos los datos del perfil son sintéticos.
