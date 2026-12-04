# Honeypot AI Analysis

> Honeypots expuestos a internet que simulan el servidor de una pequeña agencia de marketing.
> Capturan lo que hacen los atacantes reales y un motor de triaje con un modelo de lenguaje local
> lo convierte en inteligencia de amenazas: informes de campaña y reglas de detección.

## Por qué

Una empresa pequeña rara vez cae por un ataque dirigido. Cae porque alguien que escanea internet
encuentra un servidor mal configurado. Esa actividad es constante y está poco documentada desde
el lado de quien la recibe.

Quería verla llegar en lugar de leer sobre ella, y analizarla con IA sin fiarme de la IA: un
modelo que lee lo que escribe un atacante también puede ser atacado.

## Qué he construido

| | |
|---|---|
| **Concepto** | Las preguntas de inteligencia que guían todo, el alcance y la política de datos |
| **Arquitectura** | Zonas de confianza separadas y un modelo de amenazas que asume que el señuelo caerá |
| **Decisiones** | Cada elección de diseño, con su porqué y las alternativas descartadas |
| **Honeypots** | Tres señuelos que cuentan la misma historia: SSH con Cowrie, una web WordPress y un Redis expuesto. Un honeywall impide usarlos contra terceros y 71 comprobaciones automáticas miden que no se delatan |

El motor de triaje es propio y privado: aquí se documenta qué hace y qué reglas lo gobiernan, no
su código.

## Arquitectura

![Arquitectura](docs/02-arquitectura/00-arquitectura.svg)

Los atacantes solo llegan al servidor expuesto. Los eventos viajan a casa por un túnel que se
inicia desde dentro, el modelo recomienda pero nunca ejecuta, y nada se publica sin revisión humana.

## Estructura

```text
Honeypot-AI-Analysis/
├── README.md
├── docs/
│   ├── 01-concepto/       preguntas de inteligencia, alcance y política de datos
│   ├── 02-arquitectura/   diagrama y modelo de amenazas
│   ├── 03-decisiones/     decisiones de diseño y alternativas descartadas
│   └── 04-honeypots/      los tres señuelos, la contención y el realismo
└── screenshots/           capturas de los honeypots
```

Este repositorio no publica direcciones IP, dominios, nombres de host ni credenciales: publicar la
dirección de un señuelo permite identificarlo.
