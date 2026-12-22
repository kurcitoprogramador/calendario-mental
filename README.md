<div align="center">

<img src="docs/img/banner.webp" alt="Calendario Mental sobre la Pragmática sobre los diez días del año, impresa en Lima en 1584" width="100%">

# Calendario Mental

**¿Qué día de la semana cayó?** Entrenador para sacarlo de cabeza con cualquier fecha: te enseña el método del día ancla, te pone retos con cronómetro y te guarda los tiempos.

[**Abrir la app**](https://kurcitoprogramador.github.io/calendario-mental/) &nbsp;·&nbsp; [El método](#el-método-en-corto) &nbsp;·&nbsp; [Correrla en tu compu](#si-quieres-correrla-en-tu-compu) &nbsp;·&nbsp; [La API](#la-api)

<a href="https://kurcitoprogramador.github.io/calendario-mental/"><img src="docs/img/estudio.png" alt="Pestaña Estudio: el analizador muestra que el 20 de julio de 1969 fue domingo, junto a las cinco tarjetas del método y la tabla de anclas por mes" width="100%"></a>

</div>

## De qué va esto

Alguien te dice "20 de julio de 1969" y tú contestas "domingo" sin mirar el celular. Parece truco, pero es un método que se aprende. Esta app es para eso: primero lo estudias y después practicas hasta que te salga rápido.

Soy Kurt y la hice para entrenar justo ese cálculo. Se abre en el navegador, no instalas nada y no te pide cuenta.

| Secciones | Niveles | Fechas ancla por memorizar | Pruebas automáticas |
|:---:|:---:|:---:|:---:|
| 3 | 3 | 12 | 7 |

## El método, en corto

En inglés se llama *Doomsday rule*, la regla del día ancla, y es del matemático John Conway. La idea: cada año tiene un día de la semana "ancla", y en cada mes hay una fecha fácil de recordar que siempre cae en ese día.

| ene | feb | mar | abr | may | jun | jul | ago | sep | oct | nov | dic |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 3 | 28 | 14 | 4 | 9 | 6 | 11 | 8 | 5 | 10 | 7 | 12 |

En año bisiesto, enero usa el 4 y febrero el 29. Para memorizar el resto: abril, junio, agosto, octubre y diciembre van con su mismo número (4/4, 6/6, 8/8, 10/10 y 12/12). Mayo y septiembre se cruzan (9/5 y 5/9), igual que julio y noviembre (11/7 y 7/11).

Con eso, la fecha del ejemplo sale así:

1. El ancla de 1969 es viernes.
2. La fecha ancla de julio es el 11. O sea, el 11 de julio de 1969 fue viernes.
3. Del 11 al 20 hay 9 días.
4. 9 entre 7 sobra 2. Eso es el *módulo 7*: lo que queda cuando quitas las semanas completas.
5. Viernes más 2 días: domingo.

¿Y el ancla del año de dónde sale? También de cabeza. Mira 2054:

1. El ancla del siglo 2000 es martes.
2. 54 entre 4 da 13 (lo que sobra no importa). Te quedas con el 13.
3. 54 entre 7 sobra 5. Te quedas con el 5.
4. 13 + 5 = 18, y 18 entre 7 sobra 4.
5. Martes más 4 días: sábado.

## Lo que puedes hacer

### Estudiar el método

La pestaña **Estudio** es la de la captura de arriba. Tiene cinco tarjetas con las reglas, la tabla de anclas por mes y un analizador: eliges una fecha y te muestra el día, la fecha ancla que usó, el salto en días y el módulo. El botón **Hecho** guarda la sesión y suma los minutos a tu tiempo de estudio.

### Practicar con fechas

**Practica** te lanza una fecha al azar con cuatro alternativas y un cronómetro. Respondes y te dice si acertaste, cuál era el día y los cuatro pasos para llegar. Si una no te provoca, la saltas.

| Nivel | Fechas entre |
|---|---|
| Base | 2024 y 2029 |
| Medio | 2000 y 2040 |
| Duro | 1900 y 2099 |

<img src="docs/img/practica.png" alt="Pestaña Practica: un reto respondido bien, el resultado con sus cuatro pasos, el panel Ritmo y el historial de intentos con sus tiempos" width="100%">

### Entrenar sólo el ancla del año

**Ancla** separa el primer paso: sacar el día ancla de un año. Te da un año, eliges entre los siete días y al responder te desglosa la cuenta: siglo, entre 4, entre 7, suma y la versión corta para decirla de corrido. El nivel Base va de 2024 a 2035, el Medio de 2000 a 2099 y el Duro de 1600 a 2399.

<p align="center"><img src="docs/img/ancla.png" alt="Pestaña Ancla: el año 2054 respondido bien, con la cuenta paso a paso hasta llegar a sábado" width="70%"></p>

### Ver cómo vas

Arriba siempre ves tu porcentaje de acierto y tu racha, que son los días seguidos en los que practicaste. En el panel **Ritmo** están tus aciertos, tu mejor tiempo, tu tiempo medio (los dos cuentan sólo respuestas correctas) y tus minutos de estudio. El **Historial** lista tus últimos 12 intentos con su tiempo y, si fallaste, cuál era la respuesta. **Limpiar** borra todo, y antes te pregunta.

## Dónde se guarda tu progreso

Hay dos formas de usarla, y cambia dónde quedan tus datos:

- **En el link público.** Ahí no hay backend. Todo el cálculo corre en JavaScript en tu navegador y el progreso se guarda en `localStorage`, la memoria local del navegador. Se queda en ese navegador y en ese dispositivo, con tus últimos 500 intentos como máximo.
- **En tu compu, con el backend.** Un servidor en Python responde una API en JSON y guarda los intentos en SQLite, una base de datos que es un solo archivo: `data/progress.sqlite3`. Se crea sola la primera vez y no se sube al repo.

El frontend es el mismo en los dos casos. Si no encuentra la API, se pasa solo al modo estático. También lo puedes forzar agregando `?static` a la dirección.

## Si quieres correrla en tu compu

Necesitas [Python 3](https://www.python.org) (la probé con la 3.13). No hay nada que instalar con `pip`: usa sólo la librería estándar.

```bash
git clone https://github.com/kurcitoprogramador/calendario-mental.git
cd calendario-mental
python -m backend.server
```

Abre:

```text
http://127.0.0.1:8765
```

En Windows también puedes usar:

```powershell
.\run.ps1
```

O darle doble clic a `run.bat`. Si tu Python tiene otro nombre, `run.ps1` respeta la variable de entorno `PYTHON`. Y si PowerShell te dice que la ejecución de scripts está deshabilitada, usa `run.bat`, que arranca el mismo servidor.

Para correr las pruebas:

```bash
python -m unittest discover -s tests
```

Son 7 pruebas sobre la lógica del calendario: fechas conocidas, anclas en año bisiesto, el análisis de una fecha y de un año, y que los retos respeten el rango de su nivel.

## Cómo está armada

| Dónde | Qué hace |
|---|---|
| `backend/calendar_logic.py` | La regla del día ancla, el análisis de fechas y años, y el generador de retos |
| `backend/server.py` | Servidor HTTP propio, sin *framework*: sirve el frontend y la API |
| `backend/storage.py` | Guarda intentos y sesiones de estudio en SQLite y calcula el progreso |
| `backend/lessons.py` | El texto de las tarjetas y la tabla de anclas |
| `frontend/` | HTML, CSS y JavaScript sin *build*, o sea, sin paso de compilación. `app.js` repite la lógica del backend para el modo estático |
| `tests/` | Pruebas con `unittest` |

El link público es la carpeta `frontend/` tal cual, publicada en la rama `gh-pages`.

### La API

Todo va en JSON bajo `/api`:

- `GET /api/health`: confirma que el servidor está arriba.
- `GET /api/lesson`: las tarjetas y la tabla de anclas.
- `GET /api/progress`: el resumen de tu progreso.
- `GET /api/date/analyze?date=YYYY-MM-DD`: día, ancla, salto y módulo de una fecha.
- `GET /api/year/analyze?year=2026`: el ancla de un año, paso a paso. Acepta años de 1600 a 9999.
- `GET /api/practice/challenge?level=base&count=1`: retos de fechas, hasta 20 por pedido.
- `GET /api/year/challenge?level=base&count=1`: retos de años.
- `POST /api/practice/attempt`: registra una respuesta. Manda `date`, `answer`, `elapsedMs` y `level`.
- `POST /api/year/attempt`: lo mismo para un año. Manda `year`, `answer`, `elapsedMs` y `level`.
- `POST /api/progress/study`: registra una sesión de estudio. Manda `lessonKey`, `minutes` y `completed`.
- `POST /api/progress/reset`: borra todo el progreso.

Los niveles son `base`, `medio` y `duro`. Los dos pedidos de retos aceptan un `seed`, un número que fija el azar. Si no lo mandas, el servidor usa uno que depende de la fecha, así que te da los mismos retos durante todo el día.

## Lo que todavía no hace

- Los textos de la app van sin tildes ni eñes. Vas a leer "Practica", "Miercoles" y "Ano".
- En el link público el progreso vive en tu navegador. Si borras sus datos o cambias de dispositivo, empiezas de cero. No hay cuentas ni sincronización.
- Las respuestas son de alternativas. No escribes el día.
- Calcula todo con el calendario gregoriano, el de ahora, incluso para fechas muy antiguas.
- En el link público, el analizador se equivoca con los años anteriores al 100.
- El cronómetro en pantalla sigue corriendo después de que respondes. El tiempo que vale es el que queda en el historial.

## La imagen del banner

Es la primera página de la [Pragmática sobre los diez días del año](https://commons.wikimedia.org/wiki/File:Pragm%C3%A1ticaCalendarioFelipeII_1583-1584_P%C3%A1gina_1.jpg), de Felipe II, impresa en Lima por Antonio Ricardo en 1584. Es el primer impreso conocido de Sudamérica y servía para aplicar acá la reforma gregoriana: en el Perú, del 4 de octubre de 1584 se pasó de frente al 15. El ejemplar es de la John Carter Brown Library y está en dominio público. La saqué de Wikimedia Commons, la recorté y le cambié el color.
