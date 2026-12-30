# El colector

> **En resumen.** Todo lo que recibe y analiza los eventos vive en casa, en un portátil reciclado
> con Proxmox que funciona día y noche. Con 8 GB de memoria no hay margen para máquinas virtuales:
> cada servicio va en su propio contenedor LXC, con la memoria repartida al detalle.

## Por qué en casa

| Motivo | Detalle |
|---|---|
| Los datos se quedan en casa | Lo capturado se guarda y se analiza aquí. Fuera solo se consulta la reputación de IP públicas y hashes |
| El modelo es local | El análisis lo hace un modelo de lenguaje en el PC principal, sin enviar nada a terceros |
| Coste | Un portátil que ya existía, encendido 24/7, frente a un segundo servidor alquilado |
| Superficie mínima | En casa nada escucha a internet: el túnel lo abre el colector ([túnel](03-tunel.md)) |

## Contenedores, no máquinas virtuales

Proxmox está instalado directamente sobre el portátil. Con 8 GB, cada máquina virtual se llevaría
su propio sistema y su propia reserva de memoria; los contenedores LXC comparten el núcleo del
anfitrión y solo gastan lo que usan.

| Contenedor | Qué lleva | Memoria |
|---|---|---|
| Wazuh | Manager, indexer y Vector | 4,5 GB |
| n8n | n8n y PostgreSQL con la cola | 1,5 GB |
| Anfitrión | Proxmox | ~1 GB |
| Margen | Picos y caché | ~1 GB, más swap |

El diseño no cambia si el portátil pasa a 16 GB: solo se reparte más memoria.

Para que quepa, el indexer tiene un heap fijo de 1,5 GB y el dashboard de Wazuh está parado: se
arranca solo cuando hace falta. El panel propio lee directamente del indexer.

## Endurecimiento

| Medida | Para qué |
|---|---|
| SSH solo con clave | Nada de contraseñas que adivinar |
| Cortafuegos del datacenter de Proxmox | La administración solo se alcanza desde la red local |
| Cortafuegos del contenedor de Wazuh | Solo abre sus puertos de servicio, y el del indexer, solo a los equipos que lo usan |
| Servicios innecesarios desactivados | Menos puertos abiertos (por ejemplo, rpcbind) |
| Repositorios de Wazuh desactivados tras instalar | Las actualizaciones se hacen a mano y probadas, no solas |
| Sistema al día y la tapa sin suspender | Un servidor 24/7, no un portátil que se duerme |

## El modelo, aparte

El modelo de lenguaje necesita una GPU, así que corre en el PC principal y no en el colector. El
servidor del modelo exige clave y el cortafuegos de Windows solo le deja hablar con el contenedor
de n8n. Si el PC está apagado, los eventos esperan en la cola ([cola](06-cola.md)).
