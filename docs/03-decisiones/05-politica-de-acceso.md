# Cuándo deja entrar el honeypot

## El problema

Si nunca concede acceso, el único dato son intentos fallidos y los requisitos PIR-1 y PIR-4 se
quedan sin responder. Si acepta cualquier credencial, se identifica de inmediato: basta con probar
una contraseña imposible y ver si entra.

## Qué se decidió

Para las credenciales de diccionario, dos condiciones en el mismo intento:

- **La credencial es una de las válidas del servidor.** Define *qué* contraseñas funcionan.
- **Se ha alcanzado el umbral.** Define *cuándo* empiezan a funcionar. Un número de intentos entre
  2 y 6, elegido al azar por cada dirección de origen. Nunca es el primero.

El umbral no concede el acceso: solo activa la posibilidad. A partir de ahí hay que acertar con
una credencial válida.

Las credenciales derivadas de la empresa ficticia no esperan al umbral: conceden acceso al primer
acierto ([motivo](#las-credenciales-de-la-empresa-no-esperan)).

Con un umbral de 4, por ejemplo:

| Qué prueba el atacante | Resultado |
|---|---|
| 50 contraseñas aleatorias | No entra: ninguna es válida |
| Una credencial de diccionario válida en el intento 1 | No entra: aún no ha alcanzado el umbral |
| Una credencial de diccionario válida en el intento 4 | Entra |
| Una credencial válida derivada de la empresa, en cualquier intento | Entra |
| Credenciales no válidas hasta el 15, y una válida en el 16 | Entra en el 16 |

Ese retraso inicial hace que el acceso parezca el resultado de un ataque de fuerza bruta y no un
regalo.

### Por qué entre 2 y 6

La primera versión pedía entre 3 y 12. Con un solo servidor y un mes de datos es demasiado:

- En un estudio de 21 meses con tres señuelos SSH, la mitad de las direcciones no pasó de dos
  sesiones y, con un umbral de 6 a 10 intentos casi todo el tiempo, entró el 6,6 %
  ([Shamsi et al., 2022](https://arxiv.org/abs/2206.13614)).
- Un solo sensor registró unas 175 direcciones maliciosas en 30 días
  ([SANS ISC, 2026](https://isc.sans.edu/diary/33220)).

Proporción de accesos de quien lleva una credencial de diccionario válida en su lista y prueba cada
una una sola vez:

| Contraseñas de la lista | Umbral de 3 a 12 | Umbral de 2 a 6 |
|---|---|---|
| 1 | 0 % | 0 % |
| 2 | 0 % | 10 % |
| 5 | 12 % | 40 % |
| 10 | 36 % | 70 % |
| 20 | 68 % | 85 % |

*Cálculo con la contraseña correcta en una posición cualquiera de la lista. No son datos de ataques
reales.*

### Acceso por insistencia

Un bot que lleva cientos de contraseñas y ninguna de las válidas se iría sin entrar. Para no perderlo,
insistir también da opciones. Cada dirección recibe al azar un segundo umbral, mucho más alto, repartido
según dos series de Fibonacci:

| Intentos | Direcciones a las que ya se les puede abrir |
|---|---|
| 1 a 4 | 0 % |
| 5 | 1 % |
| 13 | 3 % |
| 34 | 8 % |
| 89 | 21 % |
| 233 | 55 % |
| 610 | 100 % |

*Comprobado en el laboratorio con el propio honeypot: a los 100 intentos entró el 19 % de 400 direcciones
simuladas, y a los 233, el 58 % de 150.*

Alcanzarlo no basta. La contraseña tiene que ser corriente, de una lista propia de unas 300 que aparecen en
los diccionarios de los bots. Una inventada no abre nunca, por muchos intentos que se hagan, y las que los
bots usan para descubrir señuelos están excluidas.

### Una sola contraseña por cuenta

El servidor tiene varias credenciales de diccionario válidas, para cubrir listas distintas, pero cada
visitante solo ve una por cuenta: la primera que le funciona le sirve siempre y las demás dejan de
valerle. Un servidor real no acepta dos contraseñas para el mismo usuario, y comprobarlo es una forma
conocida de descubrir un señuelo. Se exceptúan las que el intruso encuentra dentro del propio servidor.

## Las dos listas de credenciales

El proyecto maneja dos conjuntos de credenciales con funciones distintas. Conviene no confundirlos.

### Las credenciales del servidor ficticio

Forman parte del fichero de perfil y son las que de verdad abren la sesión. Son el equivalente a
la contraseña de un servidor real, y las únicas que conceden acceso.

Se eligen con dos criterios:

- **Que los bots las prueben.** Si se elige una contraseña que ningún atacante intenta nunca,
  nadie entrará jamás y el honeypot no producirá datos. Por eso una parte se toma de las
  credenciales más repetidas en los diccionarios que circulan por internet.
- **Que encajen con la empresa ficticia.** Otra parte se deriva del perfil: usuarios y
  contraseñas coherentes con su nombre, su dominio y su sector. Aportan verosimilitud, y si
  alguna de ellas llega a usarse desde otro sitio, indica que el contenido del servidor se ha
  filtrado.

Ninguna es aleatoria ni de alta entropía: si una contraseña imposible concediera acceso, el
entorno quedaría identificado como señuelo.

Como el resto del perfil, no se publican. Se versionan de forma privada, lo que permite saber, al
analizar una sesión, con qué credencial exacta se entró y desde cuándo era válida.

### Las credenciales de la empresa no esperan

El umbral está pensado para los bots, que insisten con listas largas y desde muchas direcciones.
Quien deduce una contraseña a partir de la empresa, sea una persona o un agente de IA, la prueba una
vez y, si falla, la descarta. Con el umbral, el señuelo rechazaba una contraseña correcta que no
volvería a probarse.

Proporción de accesos de quien lleva la contraseña correcta en su lista y prueba cada una una sola vez:

| Contraseñas de la lista | Con umbral | Sin umbral |
|---|---|---|
| 5 | 12 % | 100 % |
| 10 | 36 % | 100 % |
| 20 | 68 % | 100 % |

*Cálculo con el umbral inicial, de 3 a 12, y la contraseña correcta en una posición cualquiera de la
lista. No son datos de ataques reales.*

Aceptarla a la primera es también lo que haría un servidor real. Cada usuario tiene su propia
contraseña de este tipo, porque varias válidas para la misma cuenta delatarían el señuelo.

### Los diccionarios públicos

Son las listas de credenciales que circulan por internet y que usan los propios atacantes. No
conceden acceso a nada: se emplean como material de referencia, con dos fines.

- **Elegir bien las credenciales del servidor.** Indican qué prueban realmente los bots, que es
  lo que hace que el honeypot reciba accesos.
- **Saber qué es novedad.** Para afirmar que una credencial observada es nueva hace falta
  compararla con algo. Se descarga una versión concreta de esos diccionarios, se congela y se
  versiona; lo que no aparece en ella es candidato a credencial recién puesta en circulación.
  Esto es lo que responde al requisito PIR-3.

Congelar la versión es importante: si el diccionario de referencia cambia por debajo, dos
análisis hechos en fechas distintas dejan de ser comparables.

### Credenciales que encontró otra dirección

Muchos atacantes reparten el trabajo: unas direcciones prueban contraseñas y otras entran después con
la que ha funcionado. Para observarlo, una credencial de diccionario que alguien ha encontrado abre a
la primera desde otra dirección, con dos límites:

- **Solo durante 72 horas** desde que se encontró.
- **Solo si es lo primero que prueba quien llega.** Indica que ya la conocía. Quien la prueba en mitad
  de una lista espera como los demás.

Sin esos límites, el primer acierto dejaba la credencial abierta para todos el resto del tiempo.

## Qué queda registrado

La hora de entrada depende en parte del umbral, así que por sí sola no mide al atacante. Se guardan
tres momentos por separado: el primer intento, la primera credencial válida, aunque se rechace por el
umbral, y la entrada. El segundo es el que indica cuándo habría caído un servidor real. En los accesos
por insistencia coincide con la entrada, así que se analizan aparte.

Cada acceso guarda además con qué tipo de credencial se consiguió:

| Tipo | Qué indica |
|---|---|
| De diccionario | Fuerza bruta con una credencial válida del servidor |
| Por insistencia | Fuerza bruta larga; la contraseña solo vale porque el honeypot la acepta |
| Encontrada por otra dirección | Reparto del trabajo; se guarda qué dirección la encontró |
| Relacionada con la empresa | Lista preparada para el objetivo, a mano o con una herramienta |
| Cebo leído en el servidor | Robo y reutilización de una credencial |
| Dejada por el intruso | Regreso de quien ya había entrado |

## Qué se descartó

| Alternativa | Por qué no |
|---|---|
| Aceptar cualquier credencial tras N intentos, que es lo que trae Cowrie de serie | Falla la prueba de la contraseña imposible |
| Aceptar todas las credenciales válidas sin contar intentos | Con las de diccionario, concede el acceso al primer acierto y elimina la fase de fuerza bruta |
| Aplicar el umbral también a las credenciales de la empresa | Rechaza aciertos que no se repiten |
| Probabilidad creciente con cualquier contraseña | Falla la prueba de la contraseña imposible. Por eso la insistencia exige una corriente |
| Sortear el acceso en cada intento | La misma contraseña daría resultados distintos al repetirla. El umbral se fija una vez por dirección |
| Umbrales de cientos de intentos | La mayoría de los bots abandonan antes |
| Dejar abierta para todos una credencial ya encontrada | El acceso deja de costar y se pierde qué dirección la encontró |

## Qué implica

Se obtienen sesiones posteriores al acceso sin fallar la comprobación habitual de detección de
señuelos.

A cambio, el conjunto de credenciales válidas introduce un sesgo: solo se observan campañas que
usan credenciales habituales. El contador es por dirección de origen, así que una campaña muy
repartida puede no alcanzar el umbral en ninguna. Y que una dirección acierte a la primera con una
credencial encontrada por otra sugiere relación entre ambas, pero no la demuestra: pueden usar la
misma lista. Las tres limitaciones se declaran en los informes.

## Cómo se ajusta

El periodo de datos es de un mes, así que solo hay una revisión, a las 72 horas de abrir. Después la
política no se toca, para que todos los datos se recojan con las mismas reglas. Si hay un cambio, se
anota la fecha y los datos de antes y de después se analizan por separado.

| Métrica | Objetivo | Si se desvía |
|---|---|---|
| Sesiones con acceso al día | Entre 5 y 30 | Bajar o subir el umbral |
| Sesiones con acceso que ejecutan comandos | Más del 50 % | El entorno resulta poco creíble una vez dentro |
| Sesiones que prueban alta entropía y se desconectan | Vigilar tendencia | Si crece, están identificando el señuelo |
| Credenciales válidas que nunca se prueban | Revisar a las 72 horas y al final | No reflejan lo que circula |
