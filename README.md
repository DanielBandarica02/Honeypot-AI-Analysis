# Honeypot AI Analysis — De honeypots expuestos a inteligencia de amenazas

Honeypots que simulan el servidor de una pequeña agencia de marketing, preparados para exponerse a
internet. Capturan lo que hacen los atacantes; un motor de triaje con un modelo de lenguaje local
actúa como un SOC y analiza cada caso, y el resultado se publica como informes de inteligencia y
reglas de detección. Todo con una persona supervisando el proceso.

## Estado y origen de los datos

El sistema está construido y probado de principio a fin en el laboratorio. El siguiente paso es
exponerlo a internet. **Hasta entonces, todas las cifras, capturas, casos e informes de este
repositorio proceden de pruebas; ninguno corresponde a atacantes reales.**

| Origen | Qué es | Dónde aparece |
|---|---|---|
| Pruebas de laboratorio | Ataques propios contra una réplica local del servidor, que recorren el circuito completo | [Honeypots](docs/04-honeypots/), [ingesta](docs/05-ingesta/08-pruebas.md) y [seguridad de la IA](docs/07-ai-security/03-pruebas-adversarias.md) |
| Datos de ejemplo | Actividad generada por un programa, con direcciones IP reservadas para documentación. El panel la identifica con el rótulo «Datos de ejemplo» | La mayoría de las capturas del [panel](docs/06-panel/01-panel.md) |
| Producción | Ataques recibidos desde internet | Todavía no hay. Se analizarán tras un mes de exposición y se publicarán solo en la [sección 8](docs/08-produccion/01-puesta-en-produccion.md) |

## Objetivo

Una empresa pequeña rara vez cae por un ataque dirigido. Cae porque alguien que escanea internet
encuentra un servidor mal configurado. Quería ver esa actividad llegar, no leer sobre ella, y
recorrer el ciclo completo de la inteligencia de amenazas con mis propias herramientas.

El proyecto persigue tres cosas:

1. **Aprender a crear señuelos creíbles.** Honeypots coherentes entre sí, que no se delaten y que
   no puedan usarse para atacar a nadie.
2. **Usar la IA como un SOC.** Un motor de triaje con roles de analista L1, L2, L3 y SOC Lead
   sobre un modelo local, que analiza cada caso y recomienda, pero nunca ejecuta.
3. **Obtener un producto final.** Informes de campaña y reglas de detección listos para usar.

Todo bajo un modelo **human on the loop**: el análisis corre de forma automática con una persona
supervisándolo, y ningún informe se publica sin su aprobación. Como la entrada la escribe el
atacante, el propio agente de IA se trata como superficie de ataque.

## Cómo funciona

1. **Capturar.** Cuatro honeypots simulan los servicios de la agencia: SSH, su web WordPress, una
   caché Redis y la API de un modelo de IA. Registran credenciales, comandos, exploits, cargas y
   prompts, y un honeywall impide que se usen contra terceros.
2. **Recolectar.** Los eventos viajan a casa por un túnel que se inicia desde dentro. Wazuh los
   recibe, Vector los normaliza y n8n los lleva al motor de triaje.
3. **Analizar.** El motor clasifica, investiga y contrasta hipótesis con guardarraíles
   deterministas. El modelo local recomienda; los indicadores se extraen fuera de él.
4. **Supervisar.** Un panel propio con dashboard y chatbot da visibilidad sobre la actividad y
   los casos, y estima si detrás de cada ataque hay un agente de IA, un script o una persona.
5. **Publicar.** Validación automática y revisión humana antes de que salga cualquier informe o
   regla.

## Arquitectura

![Arquitectura](docs/02-arquitectura/00-arquitectura.svg)

## Herramientas

| Capa | Herramientas |
|---|---|
| Honeypots | Cowrie · honeypot web propio · Redis tras un filtro propio · imitación propia de la API de Ollama |
| Cebos | Honeytokens propios |
| Contención | nftables sobre `DOCKER-USER` · Docker endurecido |
| Transporte | WireGuard · agente de Wazuh |
| Recolección | Wazuh · Vector |
| Orquestación | n8n sobre PostgreSQL |
| Enriquecimiento | GreyNoise · AbuseIPDB · VirusTotal (se activa con la exposición a internet) |
| Análisis | Motor de triaje propio · modelo de lenguaje local en el PC principal |
| Visibilidad | Panel propio con dashboard y chatbot |
| Detección | Sigma · MITRE ATT&CK y ATLAS · ATT&CK Navigator |
| Infraestructura | Docker Compose · scripts de bash |
| Laboratorio | VirtualBox · réplica local del servidor · máquina atacante aislada |

El motor de triaje y el panel son propios y no se publican: aquí se documenta qué hacen y qué
reglas los gobiernan, no su código.

## Capacidades demostradas

- **Inteligencia de amenazas** — requisitos de inteligencia antes de recolectar, agrupación de campañas por comportamiento, indicadores con ciclo de vida
- **Ingeniería de engaño** — señuelos coherentes entre servicios, realismo medido con más de 200 comprobaciones automáticas y pruebas adversarias, cebos que cruzan servicios
- **IA aplicada al SOC** — triaje por roles sobre un modelo local, guardarraíles deterministas, human on the loop
- **Detección de agentes ofensivos de IA** — estimación de la [autoría de cada ataque](docs/06-panel/06-autoria.md) (agente de IA, script o persona) con evidencias medibles y un nivel de confianza
- **Seguridad de sistemas con IA** — un agente cuya entrada escribe el adversario, endurecido frente a inyección y sometido a pruebas adversarias
- **Contención** — control de salida por servicio, contenedores sin privilegios, modelo de amenazas que asume el compromiso
- **Threat hunting y análisis forense** — hipótesis contrastadas con los eventos que las sostienen, reconstrucción de sesiones completas
- **Detection engineering** — reglas Sigma derivadas de la actividad observada y probadas antes de proponerse, con su mapeo a MITRE ATT&CK
- **Automatización** — infraestructura reproducible con Docker Compose y orquestación del análisis con n8n

## Estructura del repositorio

```text
Honeypot-AI-Analysis/
├── README.md
├── docs/
│   ├── 01-concepto/        
│   ├── 02-arquitectura/   
│   ├── 03-decisiones/     
│   ├── 04-honeypots/     
│   ├── 05-ingesta/      
│   ├── 06-panel/         
│   ├── 07-ai-security/    
│   └── 08-produccion/     
└── screenshots/            
```

Este repositorio no publica direcciones IP, dominios, nombres de host ni credenciales: publicar la
dirección de un señuelo permite identificarlo, evitarlo o atacarlo de forma dirigida.
