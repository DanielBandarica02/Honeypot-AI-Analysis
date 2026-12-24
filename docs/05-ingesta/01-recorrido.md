# Ingesta

> **En resumen.** Cada evento que registra un honeypot llega a casa, se normaliza a un esquema
> común y espera en una cola a que el motor de triaje lo analice. Por el camino no se pierde ni se
> duplica nada, aguanta cortes del túnel y reinicios, y cada pieza tiene solo los permisos que
> necesita. En casa nada escucha a internet: el túnel se abre desde dentro.

![Del honeypot al motor de triaje](ingesta.svg)

## El recorrido de un evento

| Paso | Dónde | Qué pasa | Detalle |
|---|---|---|---|
| 1. Captura | Servidor de sensores | Cada honeypot escribe su registro en JSON | [04-honeypots](../04-honeypots/) |
| 2. Envío | Servidor de sensores | El agente de Wazuh lee los registros y los manda a casa | [Wazuh](04-wazuh.md) |
| 3. Transporte | Túnel WireGuard | Un túnel que abre el colector; por él solo pasa el agente | [Túnel](03-tunel.md) |
| 4. Recepción | Colector · Wazuh | El manager aplica reglas propias con ATT&CK y archiva cada evento | [Wazuh](04-wazuh.md) |
| 5. Normalización | Colector · Vector | Traduce cada evento al esquema común y lo guarda en el indexer | [Normalización](05-normalizacion.md) |
| 6. Cola | Colector · n8n + PostgreSQL | Agrupa los eventos por sesión y los ordena por gravedad para el motor | [Cola](06-cola.md) |
| 7. Análisis | Colector · n8n, con el modelo en el PC principal | Convierte cada sesión en un caso, y los casos relacionados en un informe en borrador | [Motor](07-motor.md) |

El colector es un portátil con Proxmox en casa, con todo en contenedores ([colector](02-colector.md)).
El modelo de lenguaje corre aparte, en el PC principal, porque necesita la GPU. Los resultados del
recorrido completo están en [Pruebas](08-pruebas.md).

## Garantías

| Qué puede pasar | Qué lo cubre |
|---|---|
| El túnel se corta | El agente guarda los eventos en su búfer y los envía al volver |
| El indexer no responde | Vector los guarda en un búfer en disco y reintenta sin límite |
| Un evento se lee dos veces (reinicio, rotación del registro) | Cada evento tiene un identificador fijo calculado de su contenido: el segundo sobrescribe al primero |
| Un evento no se puede normalizar | No se indexa a medias: va a un fichero de descartados para revisarlo |
| El PC del modelo se apaga a mitad de un análisis | El elemento vuelve a la cola al cabo de 15 minutos |
| Un elemento falla una y otra vez | Tras tres intentos deja de reintentarse solo y queda a la vista para revisarlo |

## Un usuario por servicio

Ninguna pieza usa la cuenta de administración del indexer ni de la base de datos.

| Servicio | Puede | No puede |
|---|---|---|
| Vector | Crear y escribir los índices de eventos | Leer ni borrar nada |
| n8n (motor) | Leer los eventos y escribir sus resultados | Tocar la configuración del indexer |
| n8n (cola) | Llamar a las funciones de la cola | Leer o modificar la tabla directamente |
| Panel · lectura | Leer los índices del proyecto | Escribir nada |
| Panel · revisión | Actualizar casos e informes | Borrar; tocar eventos o indicadores |

Al preparar el indexer, un script crea estos usuarios y comprueba que cada uno puede exactamente
lo que debe y nada más.

## Herramientas

| Capa | Herramientas |
|---|---|
| Virtualización | Proxmox VE con contenedores LXC |
| Transporte | WireGuard · agente de Wazuh |
| Recepción y almacenamiento | Wazuh 4.14 (manager e indexer) |
| Normalización | Vector, con la transformación escrita en VRL |
| Cola y orquestación | n8n sobre PostgreSQL |
