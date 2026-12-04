# Honeypot AI Analysis — De honeypots expuestos a inteligencia de amenazas

> Honeypots expuestos a internet que simulan el servidor de una pequeña agencia de marketing.
> Capturan lo que hacen los atacantes reales; un motor de triaje con un modelo de lenguaje local
> actúa como un SOC y analiza cada caso, y el resultado se publica como informes de inteligencia y
> reglas de detección. Todo con una persona supervisando el proceso.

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

1. **Capturar.** Tres honeypots simulan los servicios de la agencia: SSH, su web WordPress y una
   caché Redis. Registran credenciales, comandos, exploits y cargas, y un honeywall impide que se
   usen contra terceros.
2. **Recolectar.** Los eventos viajan a casa por un túnel que se inicia desde dentro. Wazuh los
   recibe, Vector los normaliza y n8n los lleva al motor de triaje.
3. **Analizar.** El motor clasifica, investiga y contrasta hipótesis con guardarraíles
   deterministas. El modelo local recomienda; los indicadores se extraen fuera de él.
4. **Supervisar.** Un panel propio con dashboard y chatbot da visibilidad sobre la actividad y
   los casos.
5. **Publicar.** Validación automática y revisión humana antes de que salga cualquier informe o
   regla.

## Arquitectura

![Arquitectura](docs/02-arquitectura/00-arquitectura.svg)

## Herramientas

| Capa | Herramientas |
|---|---|
| Honeypots | Cowrie · honeypot web propio · Redis tras un filtro propio |
| Cebos | Honeytokens propios · Canarytokens |
| Contención | nftables sobre `DOCKER-USER` · Docker endurecido |
| Transporte | WireGuard · agente de Wazuh |
| Recolección | Wazuh · Vector |
| Orquestación | n8n sobre PostgreSQL |
| Enriquecimiento | GreyNoise · AbuseIPDB · VirusTotal |
| Análisis | Motor de triaje propio · modelo de lenguaje local sobre llama.cpp |
| Visibilidad | Panel propio con dashboard y chatbot |
| Detección | Sigma · MITRE ATT&CK · ATT&CK Navigator |
| Infraestructura | Docker Compose · scripts de bash |
| Laboratorio | VirtualBox · réplica local del servidor · máquina atacante aislada |

El motor de triaje y el panel son propios y no se publican: aquí se documenta qué hacen y qué
reglas los gobiernan, no su código.

## Capacidades demostradas

- **Inteligencia de amenazas** — requisitos de inteligencia antes de recolectar, agrupación de campañas por comportamiento, indicadores con ciclo de vida
- **Ingeniería de engaño** — señuelos coherentes entre servicios, realismo medido con pruebas automáticas y adversarias, cebos que cruzan servicios
- **IA aplicada al SOC** — triaje por roles sobre un modelo local, guardarraíles deterministas, human on the loop
- **Seguridad de sistemas con IA** — un agente cuya entrada escribe el adversario, endurecido frente a inyección y sometido a pruebas adversarias
- **Contención** — control de salida por servicio, contenedores sin privilegios, modelo de amenazas que asume el compromiso
- **Threat hunting y análisis forense** — hipótesis contrastadas con datos reales, reconstrucción de sesiones de atacantes
- **Detection engineering** — reglas Sigma derivadas de actividad real, con su mapeo a MITRE ATT&CK
- **Automatización** — infraestructura reproducible con Docker Compose y orquestación del análisis con n8n

## Estructura del repositorio

```text
Honeypot-AI-Analysis/
├── README.md
├── docs/
│   ├── 01-concepto/        preguntas de inteligencia, alcance y política de datos
│   ├── 02-arquitectura/    diagrama y modelo de amenazas
│   ├── 03-decisiones/      decisiones de diseño y alternativas descartadas
│   ├── 04-honeypots/       los tres señuelos, la contención y el realismo
│   ├── 05-ingesta/         del honeypot al motor de triaje
│   ├── 06-panel/           dashboard y chatbot
│   ├── 07-ai-security/     seguridad del agente de IA
│   └── 08-productos/       informes de campaña, reglas de detección y threat hunting
└── screenshots/            capturas de cada fase
```

Este repositorio no publica direcciones IP, dominios, nombres de host ni credenciales: publicar la
dirección de un señuelo permite identificarlo, evitarlo o atacarlo de forma dirigida.
