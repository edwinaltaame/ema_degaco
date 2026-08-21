# 06 — Módulo Demo (`demo/`)

Fuentes: `demo.php` (raíz, 13 líneas), `demo/conect.php`, `demo/cuestionario_demo.php` (176
líneas), `demo/condiciones_demo.js` (89 líneas), `demo/guardar_demo.php` (143 líneas),
`demo/psicologia/psicologia_cuestionario.php` + `psicologia_condiciones.js`,
`demo/salud_alimentaria_ema/salud_alimentaria_ema_cuestionario.php` + `..._condiciones.js`.
Comparado contra `01-motor-cuestionarios.md`, `03-cuestionario-salud-mental.md` y
`04-cuestionario-salud-alimentaria.md`.

## Qué es y cómo se llega

`demo.php` (entry point raíz) carga `php/navbar_piloto.php` (una topbar minimalista, sin sesión,
sin menú — solo el logo, con un huevo de pascua: 5 clics rápidos en el logo redirigen a
`space.php`) y hace `require` **directo y único** a
`demo/salud_alimentaria_ema/salud_alimentaria_ema_cuestionario.php`. Es decir: **`demo.php` sólo
expone el cuestionario de Salud Alimentaria** — no hay ningún entry point público que sirva
Salud Física ni Salud Mental en modo demo, ni el módulo `psicologia` (ver abajo). Todo el módulo
demo corre **sin autenticación** (no hay `session_start()` con validación de login en este flujo).

**Confirmado: el modo demo usa la misma base de datos que producción.** `demo/conect.php` hace
exactamente lo mismo que `cuestionarios/conect.php`: `require_once` a `php/metodos/conect.php`,
la misma variable global `$ema`, la misma credencial hardcodeada, la misma BD `ema`. **No existe
ninguna base de datos ni credencial separada de prueba** — cualquier envío hecho desde el modo
demo público, sin login, se guarda mezclado con los datos reales de producción, en las mismas
tablas `r_*`.

## Es un fork completo del motor, no una reutilización

A diferencia de lo que el nombre sugiere, `demo/` **no llama** a `cuestionarios/cuestionario.php`
ni a `cuestionarios/condiciones.js`. Tiene su propia copia paralela de todo el motor:

| Pieza de producción (`01-motor-cuestionarios.md`) | Equivalente en demo | Diferencia real |
|---|---|---|
| `cuestionarios/cuestionario.php` | `demo/cuestionario_demo.php` | Casi línea por línea igual (mismo dispatch de 12 tipos de pregunta, mismos hidden fields). Difiere en el final: en vez del redirect hardcodeado por nombre de módulo, usa un `MutationObserver` sobre `#fin` que, apenas se muestra, espera 1.2s y redirige **siempre** a `plato.php?id=...` — sin importar qué módulo sea. Mensaje fijo en pantalla: "Ahora vamos a armar tu plato." (tiene sentido para alimentaria, sería un mensaje confuso si algún día se sirviera psicología o física por esta única ruta). |
| `cuestionarios/condiciones.js` (helpers `g`, `g_o`, `f`, `N`, `siguiente_pregunta`, `siguiente_instruccion`) | `demo/condiciones_demo.js` | Mismas 6 funciones, misma firma — **pero reimplementadas por separado**, no importadas. `siguiente_pregunta()` aquí además vuelca el objeto `resultados` completo como JSON visible en pantalla (`#resultados`), un comportamiento de depuración/transparencia que la producción no tiene (ahí se usa `DEBUG_CONDICIONES` + `console.log`, no un panel visible en la página). |
| `cuestionarios/guardar.php` | `demo/guardar_demo.php` | Misma estructura (sanea nombre de tabla solo a alfanumérico, arma columnas `pN`/`pN_oM`/`pNe`, `DELETE`+`INSERT` transaccional) — **mismo hallazgo crítico de seguridad que en producción** (ver abajo). Diferencia real: el bloque que registra el intento en `a_modulos_ema` para recálculo está **completamente comentado** (`/** ... /**/`) — el modo demo nunca marca módulos pendientes de recalcular. También añade `mysqli_report(MYSQLI_REPORT_ERROR|MYSQLI_REPORT_STRICT)` y usa `real_escape_string` explícito vía un helper `quote()`, algo que no se confirmó de forma tan explícita en el `guardar.php` de producción — no se pudo determinar en esta sección si esa es una mejora real o solo una diferencia de estilo de escritura del mismo mecanismo; revisar `01-motor-cuestionarios.md` para el detalle de producción. |

**Consecuencia de este duplicado**: cualquier corrección hecha al motor real (por ejemplo, si se
arregla el hallazgo crítico de la tabla no-whitelisteada en `guardar.php`) **no se propaga
automáticamente** a `guardar_demo.php` — hay que corregir ambos archivos por separado. Es el mismo
patrón de riesgo de divergencia ya señalado para la lógica de puntuación en `03-cuestionario-salud-mental.md`.

## `demo/salud_alimentaria_ema/` — versión desactualizada de un módulo real existente

Comparado directamente (`diff`) contra `cuestionarios/salud_alimentaria_ema/` (documentado en
`04-cuestionario-salud-alimentaria.md`), **no es una copia idéntica**: es una versión **más
antigua y más larga**.

| | Demo | Producción |
|---|---|---|
| Preguntas | **25** | 22 |
| Pantalla de instrucción inicial | Sí (`EMA_salud_alimentaria`) | No tiene ninguna |
| Ruta de condiciones | `demo/salud_alimentaria_ema/salud_alimentaria_ema_condiciones.js` | `cuestionarios/salud_alimentaria_ema/salud_alimentaria_ema_condiciones.js` |
| Motor que usa | `demo/cuestionario_demo.php` (fork) | `cuestionarios/cuestionario.php` (real) |

La lógica de branching es equivalente conceptualmente pero desfasada en la numeración (todo lo
que en producción es "p4→omite p5" aquí es "p4→omite p5" con un ítem extra más adelante que ya no
existe en la versión recortada), y el demo conserva un salto que producción ya no tiene
(`p6.3 es igual a p5`, pregunta duplicada saltada explícitamente) de forma ligeramente distinta.
En síntesis: alguien recortó el cuestionario real de 25 a 22 preguntas y quitó la instrucción
inicial, pero nunca actualizó la copia bajo `demo/` — **el demo público le muestra a cualquier
visitante sin cuenta una versión del cuestionario que ya no coincide con la que ven los usuarios
reales**.

## `demo/psicologia/` — no es una versión vieja de Salud Mental, es un módulo distinto y huérfano

Hipótesis a verificar (según la tarea original): ¿es "psicologia" una versión reducida/antigua de
`salud_mental_ema`? **No.** Es un cuestionario genuinamente distinto:

- Tabla de preguntas: `cs_servicios_psicologia` (no `cs_salud_mental_ema`).
- Tabla de resultados: `r_servicios_psicologia` (no `r_salud_mental_ema`).
- **135 preguntas** (`$num_preguntas = 135`) — muy distinto de las 228 de `salud_mental_ema`.
- `nombre_modulo = "psicologia"` — un slug propio, no relacionado.
- `psicologia_condiciones.js` (291 líneas) es autocontenido, sin relación de código con
  `salud_mental_ema_condiciones.js` (1065 líneas) más allá de reusar el mismo patrón general de
  helpers `g`/`g_o`/`f`/`N` del motor.

**Y no es alcanzable**: se buscó (`grep -rl`) cualquier `require`/`include`/enlace hacia
`demo/psicologia/psicologia_cuestionario.php` en todo el árbol de `ema_dgaco/html/` (excluyendo
`vendor/` y logs) — la única aparición es el propio archivo. `demo.php` (el único entry point del
modo demo) hace `require` fijo y exclusivo al módulo de alimentaria; nada apunta a `psicologia`.
Es **código huérfano**: existe en el repositorio, es funcional si se accede por URL directa
(`demo/psicologia/psicologia_cuestionario.php`, ya que no tiene guardas de sesión), pero no forma
parte de ningún flujo de navegación real de la aplicación actual. Probablemente un cuestionario de
un producto/iteración anterior de EMA (o de un servicio de psicología separado, dado el nombre de
sus tablas) que quedó en el árbol tras una migración.

## Ausencia de demo para Salud Física

Confirmado: no existe ningún archivo `demo/salud_fisica_ema/` ni equivalente — el modo demo nunca
cubrió el módulo de Salud Física, solo Alimentaria (alcanzable) y Psicología (huérfana, no
alcanzable). No se encontró explicación en el código de por qué; es una asimetría de producto, no
un error evidente.

## Hallazgos de seguridad/calidad

- **Mismo hallazgo crítico que en producción, aquí sin necesitar cuenta**: `guardar_demo.php`
  tiene la misma falta de whitelist real sobre el nombre de tabla (`$_POST['cuestionario']`,
  solo saneado a `[a-zA-Z0-9_]`) que `guardar.php` — pero este endpoint es alcanzable **sin
  login**, lo que en la práctica baja la barrera de explotación de "cualquier usuario
  autenticado" a "cualquier visitante anónimo de `app.ema.unam.mx`".
- **El modo demo escribe en la base de datos de producción real**, sin aislamiento — cualquier
  dato enviado desde `demo.php` (accesible sin cuenta) queda mezclado con datos reales de
  estudiantes en las mismas tablas `r_salud_alimentaria_ema`/`r_servicios_psicologia`, con un
  `id` de intento generado por `md5(fecha+rand)` que no está atado a ninguna cuenta real — no se
  determinó si algún proceso de reportes/paneles filtra estos registros "demo" de los reales; si
  no lo hace, contamina las estadísticas de producción.
- **Contenido desactualizado servido públicamente**: el cuestionario de alimentación que ve
  cualquier visitante sin cuenta (25 preguntas, con instrucción inicial) ya no coincide con el
  cuestionario real que responden los usuarios logueados (22 preguntas, sin instrucción) — mala
  primera impresión de producto además de inconsistencia de datos si alguna vez se compara.
- **Duplicación completa del motor sin mecanismo de sincronización**: cualquier fix futuro al
  motor real (`cuestionario.php`/`condiciones.js`/`guardar.php`) requiere replicarse a mano en
  `demo/` — alto riesgo de que ambas copias diverjan silenciosamente con el tiempo (ya sucedió,
  ver el caso de las 25 vs 22 preguntas).
- `demo/psicologia/` es código huérfano y alcanzable por URL directa sin autenticación ni enlace
  visible — superficie de ataque/reconocimiento innecesaria si no está en uso; candidato a
  eliminar o documentar por qué se conserva.
