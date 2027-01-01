# Wazuh

> **En resumen.** Un agente en el servidor de sensores lee los registros de los cuatro honeypots y
> vigila que nadie toque la contención. En casa, el manager aplica reglas propias mapeadas a
> MITRE ATT&CK y archiva cada evento, no solo las alertas, porque en un honeypot todo lo que llega
> es dato.

## El agente

| Configuración | Por qué |
|---|---|
| Lee los registros JSON de SSH, web, Redis y API de IA | Es la única fuente de datos de los señuelos |
| Vigilancia de ficheros en tiempo real sobre los scripts de contención y la infraestructura | Si alguien cambia el honeywall o los contenedores, se sabe al momento |
| Sin respuesta activa | Un honeypot no bloquea a nadie: el objetivo es observar, y una reacción delataría el señuelo |
| Búfer de 100.000 eventos, hasta 1.000 por segundo | Una ráfaga de escaneo no satura el envío |
| Alta con contraseña de registro | Solo se dan de alta los agentes que se esperan |

## El manager

- **Archiva todo.** Los honeypots generan pocos eventos «normales»: casi todo es actividad de
  atacantes. El manager guarda cada evento en un archivo diario, que es lo que lee
  [Vector](05-normalizacion.md). El archivo se conserva 30 días.
- **Reglas propias.** Un conjunto de reglas para los eventos de los cuatro honeypots, cada una con
  su técnica de ATT&CK: fuerza bruta, acceso con credenciales válidas, descarga de herramientas, persistencia
  en cron, explotación web, réplica maliciosa de Redis o el uso de un cebo. Se probaron una a una
  con `wazuh-logtest` antes de activarlas.
- **Reglas para vulnerabilidades recientes.** Un segundo fichero, con 18 reglas, reconoce los intentos
  contra fallos de los últimos meses y la actividad del señuelo de IA.

![Alertas de las reglas propias en Wazuh](../../screenshots/05-ingesta/wazuh-alertas.png)

*Dos ataques de prueba propios vistos en Wazuh: el acceso, cada orden y la descarga, cada uno con su
regla.*

### El orden de los ficheros importa

Wazuh carga los ficheros de reglas por orden alfabético, y una regla que depende de otra necesita que
esa otra ya esté cargada. El segundo fichero quedaba por delante del primero, así que sus reglas para
web, Redis y SSH no saltaban nunca, sin ningún error a la vista. Bastó con cambiarle el nombre. Desde
entonces, cada fichero nuevo se comprueba también con ataques de prueba en vivo.

## El indexer

| Configuración | Por qué |
|---|---|
| Heap fijo de 1,5 GB | Cabe en el contenedor sin dejar a los demás sin memoria |
| Certificado con los nombres por los que se le llama | Los demás contenedores lo verifican de verdad, sin desactivar TLS nunca |
| Solo acepta a los equipos que lo usan | n8n y el PC del panel; el resto de la red local no llega |
| Dashboard de Wazuh bajo demanda | El día a día se hace desde el panel propio |

Cada servicio que lee o escribe en el indexer confía solo en la autoridad de certificación de
Wazuh y comprueba el nombre del certificado.
