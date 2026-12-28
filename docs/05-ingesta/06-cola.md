# La cola

> **En resumen.** Los honeypots generan eventos mucho más deprisa de lo que un modelo local puede
> analizarlos, y el PC del modelo no siempre está encendido. Entre la ingesta y el motor hay una
> cola en PostgreSQL: agrupa los eventos por sesión, analiza primero lo más grave y no pierde
> nada aunque el análisis se corte a mitad.

## Qué se encola

| Regla | Por qué |
|---|---|
| La unidad es la sesión | Un atacante se entiende por lo que hizo de principio a fin, no evento a evento. La web no tiene sesión: se agrupa por IP y hora |
| Solo sesiones cerradas | Se espera a la desconexión o a 10 minutos de silencio, para no analizar media sesión |
| La severidad la calcula el código | Con reglas fijas, antes de que intervenga la IA; el modelo no puede bajarla después |
| Un ataque a una vulnerabilidad reciente reconocida no se queda en severidad baja | El honeypot ya sabe qué se intentaba explotar: siempre merece un análisis |
| Un prompt que intenta manipular a una IA tampoco se queda en baja | Se busca al encolar, con el mismo detector que usa el análisis. Si el prompt es demasiado largo para leerlo ahí, sube igualmente y lo revisa el motor |
| Lo de severidad baja no pasa por la IA | Se agrupa por IP y día y se cierra en bloque: el modelo se reserva para lo que aporta |
| Lo cerrado se reabre si pasa algo nuevo | En la web, una IP puede volver dentro de la misma hora. Si llegan eventos relevantes o sube la severidad, se analiza otra vez y abre su propio caso |
| Lectura con solape | Cada lectura repasa también las dos horas anteriores, para no perder eventos que llegaron tarde; encolar dos veces lo mismo no lo duplica. |

## Cómo se reparte el trabajo

```text
pendiente  →  procesando  →  completada
    ↑              │
    └── fallo ─────┘   (máximo 3 intentos)
```

- **Lo más grave primero.** La severidad alta se adelanta; dentro de la misma severidad, va
  primero lo más antiguo.
- **Nadie coge lo mismo dos veces.** Cada ejecución toma su elemento de forma atómica, aunque haya
  varias a la vez.
- **Nada se queda colgado.** Si un elemento lleva más de 15 minutos en proceso (el PC se apagó, n8n
  se reinició), vuelve a la cola.
- **Los errores no dan vueltas para siempre.** Tras tres fallos, el elemento deja de reintentarse
  solo y queda en una vista de atascados, con el motivo de cada fallo.

## Mínimo privilegio en la base de datos

n8n entra en PostgreSQL con un usuario que **solo puede llamar a las funciones de la cola** y leer
su estado. No puede hacer un `UPDATE` ni un `DELETE` sobre la tabla: toda la lógica (prioridad,
reintentos, devolución a la cola) está en la base de datos, en un único sitio, y no repartida por
los flujos.

## n8n endurecido

| Medida | Qué evita |
|---|---|
| Servicio de systemd aislado: solo escribe en su carpeta, sin acceso a `/home`, sin escalada de privilegios | Que un fallo de n8n o de un nodo toque el resto del sistema |
| HTTPS con certificado propio | Credenciales en claro por la red local |
| Credenciales guardadas cifradas | Que una copia de la base de datos las revele |
| Sin telemetría ni conexiones a los servidores de n8n | Que salga nada de casa sin decidirlo |
| Los nodos no leen variables de entorno | Que un flujo acceda a secretos del sistema |
| Instalación con los scripts de npm restringidos | Solo se ejecutan los de los módulos nativos que n8n necesita; los de telemetría y extras quedan fuera |
| Historial de ejecuciones de 7 días | Que los datos de los atacantes se acumulen donde no hace falta |
| Verificación TLS contra la autoridad de Wazuh | Hablar con un indexer que no es el nuestro |

El análisis que hace el motor con lo que sale de la cola se describe en
[El motor de triaje](07-motor.md); su código no se publica ([por qué](../03-decisiones/06-motor-privado.md)).
