# Wazuh

> **En resumen.** Un agente en el servidor de sensores lee los registros de los tres honeypots y
> vigila que nadie toque la contención. En casa, el manager aplica reglas propias mapeadas a
> MITRE ATT&CK y archiva cada evento, no solo las alertas, porque en un honeypot todo lo que llega
> es dato.

## El agente

| Configuración | Por qué |
|---|---|
| Lee los registros JSON de SSH, web y Redis | Es la única fuente de datos de los señuelos |
| Vigilancia de ficheros en tiempo real sobre los scripts de contención y la infraestructura | Si alguien cambia el honeywall o los contenedores, se sabe al momento |
| Sin respuesta activa | Un honeypot no bloquea a nadie: el objetivo es observar, y una reacción delataría el señuelo |
| Búfer de 100.000 eventos, hasta 1.000 por segundo | Un corte del túnel no pierde eventos; una ráfaga de escaneo no satura el envío |
| Alta con contraseña de registro | Solo se dan de alta los agentes que se esperan |

## El manager

- **Archiva todo.** Los honeypots generan pocos eventos «normales»: casi todo es actividad de
  atacantes. El manager guarda cada evento en un archivo diario, que es lo que lee
  [Vector](05-normalizacion.md). El archivo se conserva 30 días.
- **Reglas propias.** Un conjunto de reglas para los eventos de los tres honeypots, cada una con
  su técnica de ATT&CK: fuerza bruta, acceso con credenciales válidas, descarga de herramientas, persistencia
  en cron, explotación web, réplica maliciosa de Redis o el uso de un cebo. Se probaron una a una
  con `wazuh-logtest` antes de activarlas.

## El indexer

| Configuración | Por qué |
|---|---|
| Heap fijo de 1,5 GB | Cabe en el contenedor sin dejar a los demás sin memoria |
| Certificado con los nombres por los que se le llama | Los demás contenedores lo verifican de verdad, sin desactivar TLS nunca |
| Solo accesible desde la red local | Lo usan n8n y el panel; nada más |
| Dashboard de Wazuh bajo demanda | El día a día se hace desde el panel propio |

Cada servicio que lee o escribe en el indexer confía solo en la autoridad de certificación de
Wazuh y comprueba el nombre del certificado.
