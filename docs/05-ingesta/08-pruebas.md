# Pruebas

> **En resumen.** Antes de abrir nada a internet se atacó el sistema completo desde la red del
> laboratorio. Un ataque por SSH acabó en un caso analizado 2 minutos y 42 segundos después, sin
> que nadie interviniera, y dos casos relacionados dieron lugar a un informe y a una regla en
> borrador. Las pruebas también sacaron siete fallos, que se corrigieron.

Todas las cifras son del 24 de diciembre de 2026 y están en hora UTC; las capturas muestran la hora
local, una más. **Todo el tráfico es propio: ninguna cifra corresponde a atacantes reales.**

## El primer caso, paso a paso

El ataque imita a un bot: entra con una contraseña débil, reconoce el sistema, descarga un fichero y
deja una tarea programada.

| Hora | Qué pasó |
|---|---|
| 20:50:56 | Se lanza el ataque contra el honeypot SSH |
| 20:52:34 | La sesión, ya cerrada, entra en la cola con severidad alta |
| 20:53:38 | Se crea el caso C-1000, tras 34 segundos de análisis de los cuatro roles |
| 20:54:01 | Se repite el mismo ataque |
| 20:54:06 | Se lanza un ataque distinto |
| 20:55:05 | La repetición se suma a C-1000 por su huella, sin llamar al modelo |
| 20:55:52 | El ataque distinto abre el caso C-1001 |
| 21:09:34 | El motor redacta el informe de campaña con los dos casos |
| 21:10:27 | Añade una propuesta de regla Sigma |

El caso y el informe se ven en [El motor de triaje](07-motor.md).

## Los señuelos

| Prueba | Qué comprueba | Resultado |
|---|---|---|
| Realismo | Que cada servicio responde como el software real y cuadra con los demás | 107 de 107 |
| Detección | Que las técnicas para reconocer un honeypot no lo reconocen | 89 de 89, con un aviso |
| Cebos | Que los ataques a vulnerabilidades recientes reciben la respuesta esperada | 17 de 17 |
| Registro de los cebos | Que esos ataques quedan registrados e identificados | 12 de 12 |

El aviso es el certificado autofirmado de la web del laboratorio. El detalle está en
[Realismo](../04-honeypots/06-realismo.md), y lo que cada contenedor puede alcanzar, en
[Contención](../04-honeypots/05-contencion.md#comprobado-desde-dentro).

## La ingesta

Eventos recibidos ese día hasta las 21:54, con las pruebas anteriores incluidas:

| Sensor | Eventos |
|---|---|
| SSH | 294 |
| Redis | 109 |
| Web | 57 |
| API de IA | 55 |
| **Total** | **515** |

- **Ninguno descartado:** Vector pudo traducir todos los eventos.
- **Vulnerabilidades identificadas:** 17 eventos llegaron etiquetados con la vulnerabilidad que se
  intentaba explotar, 12 distintas en total.
- **Reglas nuevas de Wazuh:** las 13 muestras de prueba activaron la suya, y 15 de las 18 reglas
  saltaron además con tráfico en vivo.

## El motor

El modelo es Qwen3.5 9B, cuantizado a 4 bits (Q4_K_M), sobre llama.cpp en el PC principal. Hasta las
21:55 salieron 28 elementos de la cola:

| Cómo se resolvió | Elementos | Casos nuevos |
|---|---|---|
| Análisis completo, con los cuatro roles | 18 | 18 |
| Sumado a un caso por su huella | 2 | 0 |
| Cerrado en L1 | 3 | 0 |
| Severidad baja, cerrado sin IA | 5 | 0 |

Dos de las tres sesiones que cerró L1 eran intentos de explotar una vulnerabilidad. Desde entonces, L1
ya no puede cerrar ninguna.

Tiempo de análisis de esos 18 casos, sin contar la espera en la cola:

| Mínimo | Mediana | Media | Máximo |
|---|---|---|---|
| 18,0 s | 34,5 s | 43,6 s | 108,5 s |

Los más largos coinciden con varios análisis a la vez.

| Rol | Llamadas | Tokens leídos | Tokens escritos | Petición más grande |
|---|---|---|---|---|
| L1 | 21 | 30.808 | 2.961 | 3.808 |
| L2 | 18 | 36.025 | 7.938 | 9.823 |
| L3 | 18 | 36.450 | 8.372 | 3.766 |
| SOC Lead | 18 | 42.257 | 7.015 | 4.173 |

Cada petición dispone de 16.384 tokens de contexto, así que la más grande ocupó el 60 %. El motor
estima el tamaño antes de enviar, y lo real se quedó siempre entre el 77 % y el 80 % de lo estimado:
la estimación es prudente, como debe ser. Las 75 respuestas llegaron terminadas y con el formato
correcto, y no quedó ningún elemento atascado en la cola.

## Qué se encontró y se corrigió

| Fallo | Por qué importaba | Corrección |
|---|---|---|
| Las reglas nuevas de Wazuh para web, Redis y SSH no saltaban | Wazuh lee los ficheros por orden alfabético, y las leía antes que las reglas de las que dependen | Otro nombre de fichero |
| Los contenedores alcanzaban el acceso de administración de su propio servidor | Un honeypot comprometido habría podido probar contraseñas contra él | Una regla más en el honeywall, comprobada desde los cuatro |
| El indexer aceptaba conexiones de toda la red local | Más equipos de los necesarios podían intentar entrar | Limitado a los que lo usan |
| Los ataques a las vulnerabilidades más recientes se cerraban sin analizar | Las reglas de severidad eran anteriores y no los conocían | Reglas ampliadas; se comprobó que 46.208 eventos anteriores conservan su severidad |
| Una contraseña cebo usada por SSH no se reconocía | Se perdía la señal más clara de reutilización de credenciales | Identificada desde el honeypot hasta el panel |
| Un evento del señuelo de IA detenía la cola entera | La base de datos no aceptaba el sensor nuevo y fallaba todo el lote | El sensor nuevo, aceptado |
| El monitor de la IA daba error si no había datos | Se veía como una avería del panel | Ya no falla, y una prueba nueva lo comprueba |

## Qué no demuestran estas pruebas

- **Cómo se comporta ante atacantes reales.** El tráfico es propio y repetitivo; el de internet es
  más variado y más abundante.
- **Si los análisis son buenos.** Está medido que llegan completos y a tiempo. La calidad de lo que
  dicen la tiene que valorar una persona, caso a caso.
- **Que los textos salgan siempre limpios.** Cada campo tiene una longitud máxima y a veces corta
  una frase: se ve al final del análisis de L1 en el primer caso.
- **La resistencia a cortes y reinicios.** Un corte largo del túnel y un reinicio del colector se
  prueban aparte, contando los eventos enviados y recibidos.
