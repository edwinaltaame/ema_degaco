# Cuestionario: Salud Alimentaria EMA

Fuente: `ema_dgaco/html/cuestionarios/salud_alimentaria_ema/salud_alimentaria_ema_cuestionario.php`
(22 líneas) y `salud_alimentaria_ema_condiciones.js` (55 líneas). Sin documento
`documentacion_salud_*.php` interno y sin wiki previa en `app-dgas.wiki` — este documento es la
primera fuente escrita sobre este módulo.

## Hallazgo estructural importante: el contenido NO está en el código

A diferencia de lo que los tres módulos de cuestionario podrían sugerir por analogía con los
volcados HTML ya auditados (`seccionesfisicaema.html`/`seccionesmentalema.html`, que traían el
texto de cada pregunta embebido), **`salud_alimentaria_ema_cuestionario.php` no contiene ninguna
pregunta, opción ni texto** — es puro archivo de configuración:

```php
$consulta = "SELECT * FROM cs_salud_alimentaria_ema";
$titulo = "salud_alimentaria_ema";
$ruta_condiciones = "cuestionarios/salud_alimentaria_ema/salud_alimentaria_ema_condiciones.js?v=1";
$num_preguntas = 22;
$id_inputs = array();
$ids_instrucciones = array();
$indices_instrucciones = array();
$id_input_retro = "retroalimentacion_salud_alimentaria_ema";
$id_consultas = array();
$base_resultados = "r_salud_alimentaria_ema";
$nombre_modulo = "salud_alimentaria_ema";
include("../../cuestionarios/cuestionario.php");
```

El motor genérico (`cuestionarios/cuestionario.php`, documentado en `01-motor-cuestionarios.md`)
hace `SELECT * FROM cs_salud_alimentaria_ema` contra MySQL y por cada fila (`$c`) construye el
HTML de la pregunta según `$c['tipo']`, usando el texto de `$c['pregunta']`, las opciones de
`$c['respuesta']` (labels separados por coma) y `$c['valor_respuesta']` (valores separados por
coma) — confirmado leyendo `php/preguntas/dicotomica.php` y `radio_opciones.php`. **No existe
ningún volcado `.sql` en este repositorio** (`find . -iname '*.sql'` sin resultados) — el
contenido real (enunciados, opciones, tipo de cada una de las 22 preguntas) vive únicamente en la
tabla MySQL `cs_salud_alimentaria_ema` de la base de datos en vivo, a la que este dump de código
no da acceso.

**Consecuencia práctica**: no es posible documentar aquí el enunciado literal de cada pregunta
como sí se hizo (a mano, leyendo HTML ya renderizado) para Salud Física y Salud Mental. Para
completar esa tabla pregunta-por-pregunta hace falta uno de: (a) un volcado HTML ya renderizado
de este módulo específico (como los que ya existen para física/mental en `./referencias/`), o (b)
acceso de lectura a la tabla `cs_salud_alimentaria_ema` en la base de datos `ema`.

## Lo que sí se puede documentar desde el código: estructura y flujo

- **22 preguntas** (`p1`–`p22`), numeración de campo consecutiva sin saltos declarados en config
  (a diferencia de Física, que salta `p27`, o Mental, que tiene `p145` vacío — aquí no hay
  evidencia de huecos, pero solo se confirmaría con la tabla real).
- **Sin puntuación ni retroalimentación**: el propio `condiciones.js` lo dice explícitamente
  (`// no hay puntuaciones ni retroalimentacion en este cuestionario`) — a diferencia de Salud
  Mental (que calcula PCL-5/GAD-7/PHQ-9, etc.), este cuestionario es puramente de recolección de
  hábitos, sin cálculo de riesgo ni mensaje de retro condicionado.
- Guarda resultados en la tabla `r_salud_alimentaria_ema` (via `guardar.php` del motor genérico —
  mismo patrón que los otros 2 módulos).

## Lógica de branching (`salud_alimentaria_ema_condiciones.js`)

El comentario de cabecera del archivo (`// cs_salud_mental_ema (p1-228)`) está **copiado y
pegado por error** del módulo de salud mental — residuo de haber clonado ese archivo como punto
de partida; no describe este módulo. Es una inconsistencia menor de documentación interna, no
afecta el comportamiento (el código funcional sí usa `num_preguntas = 22` correctamente vía la
variable `act`/`siguiente` estándar del motor).

Reglas de salto explícitas, en orden de aparición:

| Condición | Efecto |
|---|---|
| Al responder p2 con valor `0` (No) | Salta directo a p4 (omite p3, presumible sub-pregunta de detalle de p2) |
| Al responder p4 con valor `0` (No) | Salta directo a p6 (omite lo que el propio comentario llama "p4.1", campo interno 5) |
| Al responder p6 (llamado p6 en el comentario, campo interno `act==7`) con valor `0` (No) | Salta directo al campo interno 11 (omite campos internos 8, 9, 10 — el comentario los describe como "p6.1–p6.3") |
| Al llegar al campo interno 9 | Se omite igualmente porque "p6.3 es igual a p5" (pregunta duplicada, salta a 11 sin evaluarla) — indicio de que el cuestionario fue editado/recortado en algún momento y quedó un campo huérfano nunca alcanzable |
| Al llegar a p22 (última) | Marca fin de cuestionario (`$("#siguiente").val("400")`, muestra `#fin`) — mismo patrón de "código de salida 400" que previsiblemente comparten los otros módulos |

Nótese la distinción entre "número de pregunta visible" (p2, p4, p6, p22 tal como las nombran los
comentarios) y "índice interno de campo" (`act`, que en algunos tramos va desfasado del número
usado en el comentario — p.ej. el comentario dice "p6" pero la condición compara `act == 7`). Esto
sugiere que en algún punto se insertó o eliminó una pregunta y los comentarios no se actualizaron
— relevante si alguien va a modificar este archivo: **confiar en los valores de `act` en el
código, no en los números que usan los comentarios.**

## Relación con el generador de menú/plato — investigada y descartada

La hipótesis natural (que las respuestas de este cuestionario alimenten a `api/generateMenu.php`,
`generateSleepRoutine.php`, `generateWorkout.php`, o al módulo interactivo "plato del bien comer")
**no se confirma en el código**:

- `grep` de `r_salud_alimentaria_ema` y `cs_salud_alimentaria_ema` contra `api/generateMenu.php`,
  `generateSleepRoutine.php`, `generateWorkout.php`, `plato.php` y `admin_plato.php`: **cero
  coincidencias**.
- Sí existe una tabla con nombre parecido, `r_salud_alimentaria_plato_ema`, referenciada en
  `guardar_plato.php`/`debug_plato.php` — pero es una tabla **distinta y no relacionada**: guarda
  el registro de alimentos que el usuario arma manualmente en la herramienta interactiva de plato
  (columnas `alimento_id`, `peso_g`, `kcal`, `prot`, `grasa`, `carb` por cada comida), no las
  respuestas de las 22 preguntas de hábitos. La coincidencia de nombres (`salud_alimentaria_ema`
  vs `salud_alimentaria_plato_ema`) es solo temática/organizativa, no un vínculo funcional.

**Conclusión**: el cuestionario de Salud Alimentaria (22 preguntas de hábitos) y la herramienta de
"plato del bien comer" (`08-plato-nutricion.md`, cubierta aparte) son features independientes que
comparten prefijo de nombre pero no comparten datos en este código. Si en la intención de producto
debieran estar conectadas, hoy no lo están — vale la pena confirmarlo con el equipo de producto.

## Hallazgos de seguridad/calidad

- El comentario de cabecera copiado-pegado de otro módulo (arriba) es una señal de que este
  archivo se originó clonando `salud_mental_ema_condiciones.js` — vale la pena revisar si hay más
  residuos de ese origen no detectados en esta pasada acotada.
- Mismo patrón de acceso a MySQL sin prepared statements que el resto de la app (ver
  `18-seguridad-y-notas.md` para el hallazgo consolidado).
