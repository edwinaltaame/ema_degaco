# 13 — Gráficas y reportes

Fuentes: `graficas.php`, `graficas_mental.php` (raíz) + `graficas/barras.php`, `barrasM.php`,
`barras_mental.php`, `barrasM_mental.php`, `boxplot.php`, `boxplot_mental.php`.

## Qué es

Un explorador de gráficas pregunta-por-pregunta para administradores: se elige una pregunta de
Salud Física o Salud Mental de un `<select>` y se renderiza, vía AJAX, una gráfica Plotly agregada
por sexo (Mujer/Hombre/Prefiero no contestar) sobre todas las respuestas guardadas en la BD.
`graficas.php` cubre Salud Física, `graficas_mental.php` cubre Salud Mental — no existe un
equivalente para Salud Alimentaria.

## Flujo

1. `graficas.php`/`graficas_mental.php` (páginas contenedoras): validan sesión
   (`privilegios == 1` admin general, o `== 4` admin de entidad con `plantel_asignado`, que
   agrega un filtro `&plantel=...` a las URLs internas), listan todas las preguntas de
   `cs_salud_fisica_ema`/`cs_salud_mental_ema` (excluyendo ids no-pregunta: `25,26,27` en física
   por la Snellen/salto; `145` en mental por el div vacío ya conocido) en un `<select>`, y al
   elegir una disparan un `$.get()` hacia el sub-script correspondiente según el `tipo` de la
   pregunta:
   - `OpcionesM` / `OpcionesME` (checkboxes multi-opción) → `barrasM(.php)` / `barrasM_mental.php`
   - `Likert` / `Numero` → `boxplot(.php)` / `boxplot_mental.php`
   - cualquier otro tipo (Dicotómica, radios, etc.) → `barras(.php)` / `barras_mental.php`
2. Cada sub-script en `graficas/` arma un query agregado en vivo (no hay tabla precalculada — no
   hay relación con `recalcular_salud_mental.php`/sección 12, estas gráficas leen directo
   `r_salud_fisica_ema`/`r_salud_mental_ema`) y devuelve un `<script>` que llama
   `Plotly.newPlot(...)`; el HTML padre lo inyecta con `$('body').append(data)`.
3. Caso especial en `graficas_mental.php`: al elegir p16 ("¿qué edad tenías cuando…") se renderiza
   además, automáticamente, la gráfica de p146 debajo — son las dos preguntas de "primera vez"
   que el propio branching del cuestionario ya trata como relacionadas (ver `03-cuestionario-salud-mental.md`).

### Por qué "barras" vs "barrasM" vs "..._mental"

- **`barras` vs `barrasM`**: la M es de "Múltiple" (tipo de pregunta con varias opciones
  marcables independientes, columnas `pN_o1..oM`), no de "Mental". `barras` grafica una sola
  columna de valor único por persona; `barrasM` cuenta, por cada opción, cuántas personas la
  marcaron.
- **Sufijo `_mental`**: no es duplicación gratuita — es porque el módulo de Salud Mental
  (`r_salud_mental_ema`) no guarda el sexo de la persona en su propia tabla; los scripts `_mental`
  necesitan un `JOIN` contra `r_salud_fisica_ema` (por `id`) para obtener `p1` como sexo, mientras
  que los scripts sin sufijo leen `p1` de su propia tabla `r_salud_fisica_ema` directamente. Es
  una diferencia real de esquema, no solo de nombre.

## Control de acceso y seguridad de los sub-scripts (`graficas/*.php`)

A diferencia del patrón "auth solo en la envoltura" ya detectado como recurrente en varias
secciones de este proyecto (panel administrativo, motor de cuestionarios), **los 6 sub-scripts de
`graficas/` sí revalidan sesión y rol por sí mismos** (`if (!isset($_SESSION['privilegios']) ||
($_SESSION['privilegios'] != 1 && $_SESSION['privilegios'] != 4)) { http_response_code(403);
exit(...); }`), independientemente de la página contenedora. Son alcanzables por URL directa pero
exigen sesión válida de admin/admin-de-entidad — correctamente protegidos.

También validan bien la entrada:
- El parámetro `pregunta` (que se interpola directo como nombre de columna SQL, ej. `r.$pregunta`)
  se valida contra `^p\d+$` antes de usarse — anti-inyección por whitelist de formato, no por
  escapado.
- El parámetro `plantel` sí pasa por `mysqli_real_escape_string` antes de ir a un `LIKE`.
- `boxplot.php`/`barras.php`/`barrasM.php` (física) validan además `fecha_min`/`fecha_max` contra
  un regex de fecha.

`barrasM_mental.php` contiene un bloque grande (~68 líneas) de código **comentado y muerto** —una
versión anterior de la misma lógica, sin filtro de plantel ni JOIN, dejada como comentario en vez
de borrada. No afecta funcionalidad (está dentro de `/* ... */`) pero es ruido de mantenimiento.

## Hallazgos de seguridad/calidad

- **Positivo, contrasta con el resto de la app**: control de acceso correcto y consistente en los
  6 archivos de `graficas/`, con validación de entrada por whitelist para el nombre de columna
  interpolado — de los módulos mejor escritos revisados hasta ahora, junto con
  `admin_overrides.php` (sección 09) y `atencion.php`/`atencion_api.php` (sección 10).
- **Menor, XSS teórico de baja explotabilidad**: el texto de la pregunta (`$texto`, viene de
  `cs_salud_fisica_ema.pregunta`/`cs_salud_mental_ema.pregunta`) se interpola sin escapar dentro
  de un literal JS (`innerHTML = "<?php echo trim($texto); ?>"`) en los 6 scripts. Si ese texto
  contuviera comillas o `</script>` rompería el JS generado o permitiría XSS — pero el contenido
  de esa columna solo lo puede editar quien tenga acceso de administrador a la definición de
  cuestionarios (`cs_*`), no un usuario final, así que el vector real de explotación es estrecho
  (requiere ya tener acceso admin a otra parte de la app).
- Código muerto comentado en `barrasM_mental.php` (limpieza menor, sin riesgo).
- No hay gráficas para Salud Alimentaria — hueco de reporting, no bug.
