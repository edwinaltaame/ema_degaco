# 12 — Recálculo y scoring clínico (Salud Mental)

Cubre: `recalcular_salud_mental.php` (raíz), `php/metodos/recalcular_salud_mental.php`,
`php/metodos/panel/recalcular_salud_mental.php` (los tres son el **mismo archivo, byte a byte**
— `md5sum` idéntico, 443 líneas — simplemente copiado en tres rutas distintas), y
`php/metodos/panel/recalculo_mental.php` (324 líneas, variante con logging verboso). También se
revisaron `php/metodos/panel/precalcular.php` (1,688 líneas) y `precalcular_entidad.php`
(456 líneas) para entender qué consumen de este cálculo.

## Pregunta crítica: ¿quién calcula el puntaje real?

**El servidor NO recalcula nada al momento de guardar. Confía por completo en el puntaje que
calculó el JavaScript del navegador y lo persiste tal cual.**

Evidencia en `cuestionarios/guardar.php` (el único endpoint que recibe el envío del cuestionario,
documentado en `01-motor-cuestionarios.md`):

```php
$fixed = [
    'id'                   => ['val'=>$_POST['id'] ?? '', ...],
    ...
    'puntuacion'           => ['val'=>$_POST['puntuacion'] ?? '', ...],
    'puntuacion_retro'     => ['val'=>$_POST['puntuacion_retro'] ?? '', ...],
];
...
$sql = "INSERT INTO `$tabla` (...) VALUES (...)";  // valores tal cual llegaron por POST
```

No hay una sola línea en `guardar.php` que abra los `p1..p228` recién guardados y recompute
`puntuacion`/`puntuacion_retro`/`id_retroalimentacion` — simplemente inserta los tres campos con
el valor que el navegador ya trae calculado (el mismo cálculo que hace
`salud_mental_ema_condiciones.js` client-side, replicado — según dice el propio docblock de
`recalcular_salud_mental.php` — en PHP en este archivo).

La única pieza que SÍ recalcula server-side con la fórmula real es
`recalcular_salud_mental.php` — pero es un **script de mantenimiento por lotes, no un paso del
flujo de guardado**:

```php
/**
 * Recalcula puntuacion, puntuacion_retro, id_retroalimentacion y riesgos
 * para TODOS los registros de r_salud_mental_ema...
 * Ejecutar una sola vez desde CLI:  php recalcular_salud_mental.php
 * O desde navegador (proteger después).
 */
```

Procesa **todas** las filas de `r_salud_mental_ema` en un solo `SELECT *`, recalcula con la
fórmula completa (ver abajo) y hace `UPDATE ... WHERE id_ema = ?` con `mysqli_stmt_prepare`
(parametrizado, correcto). Se confirmó por `grep` en todo el repo que **ningún archivo de la app
lo invoca automáticamente** — ni desde `guardar.php`, ni desde ningún botón de panel visible en
código (los tres duplicados están pensados para CLI; `panel/recalculo_mental.php`, la variante
con logging, tampoco tiene ningún caller dentro del repo). Si existe un cron en el servidor que lo
dispare periódicamente, no es visible en este export — hay que confirmarlo operativamente con el
equipo de EMA.

**Consecuencia práctica:** el campo `r_salud_mental_ema.id_retroalimentacion` (que clasifica cada
registro en `EMA_prevencion`/`EMA_leve`/`EMA_moderado`/`EMA_grave`/`EMA_especial`, y que
`precalcular_entidad.php` usa tal cual con `LIKE 'EMA_grave'` etc. para armar los conteos de casos
detectados del panel administrativo) refleja el cálculo del servidor **solo si alguien ejecutó el
script de recálculo después de ese envío**. Hasta entonces, refleja lo que mandó el navegador.
Como `guardar.php` tampoco valida que `id` (el número de cuenta del registro que se
inserta/borra) corresponda a la sesión activa — no hay ni un solo `$_SESSION` en todo el
archivo — el mismo POST manipulable permite además dirigir el guardado a **cualquier** `id`, no
solo al propio. En conjunto esto es: (a) manipulación del propio nivel de riesgo — incluida la
categoría `EMA_especial`, reservada a riesgo suicida inminente (ver abajo) — con una petición
HTTP editada a mano, y (b) sobreescritura/borrado del registro de **cualquier otra persona** vía
el mismo endpoint, sin autenticación de propiedad. Ver detalle también en
`01-motor-cuestionarios.md`; aquí se documenta por su impacto directo sobre la integridad del
dato clínico.

## Fórmulas y cutoffs reales (fuente autoritativa: este script, no la documentación interna)

Constantes: `f($r,$from,$to)` suma `p{n}` para n en el rango; `g($r,$n)` lee `p{n}` como entero;
`g_o($r,$n,$o)` lee `p{n}_o{o}` (opción de checkbox).

| Instrumento | Suma/fuente | Cutoffs → gravedad |
|---|---|---|
| Exposición a trauma | `f(1,16) + g(146)` | Se reporta, no dispara gravedad por sí sola |
| **PCL-5** (estrés postraumático) | `f(17,26)` | **La suma nunca se compara contra ningún umbral en este script.** La gravedad de esta sección sale exclusivamente de p25 (categoría de duración, 1 o 2) × p26 (interferencia, ≤3 o >3) — no del PCL-5 estándar (que normalmente usa corte ≥31/80). Ver nota de calidad abajo. |
| **Ansiedad** (GAD-7-like) | `f(27,33)` | 3–9 → leve (`gravedad_1`); 10–13 y p34<3 → moderada (`gravedad_2`); ≥14, o (>9 y p34>2) → marcada (`gravedad_3`). (GAD-7 estándar usa 5/10/15; aquí es 3/10/14 modulado por impacto funcional p34) |
| **Depresión** (PHQ-9-like) | `f(35,43)` | Mismo patrón que ansiedad: 3–9 leve, 10–13 con p44<3 moderada, ≥14 o (>9 y p44>2) marcada |
| **Riesgo suicida** | p45–p49 (combinatoria, no suma) | `f(45,46)>0 y f(47,49)==0` → bajo (1); + p48==1 → moderado (2); p47==1 y p49==0 → alto/muy alto (3, según p48); **`p49==1` → `gravedad_4` → categoría única `EMA_especial`** (riesgo inminente, prevalece sobre cualquier otra sección) |
| Tabaco | `g(53)+f(57,60)` | 4–26 moderado, >26 grave |
| Alcohol / Cannabis / Cocaína / Estimulantes / Inhalantes / Sedantes / Alucinógenos / Opiáceos / Otra sustancia | `f` sobre 6 preguntas c/u (ASSIST-WHO) | 11–26 moderado, >26 grave (igual al corte estándar ASSIST) |
| Uso inyectado | p147==2 (alguna vez inyectado) | inyectada==0 → moderado; ≥1 → grave |
| TDAH | conteo de ítems ≥3 en p152-162 (inatención) / p163-173 (hiperactividad) / p175-178 (impacto adulto) | ≥6 síntomas en un solo dominio → TDAH infantil; + p174==1 y ≥2 ítems de impacto → TDAH adulto con impacto funcional → `gravedad_2` |
| Oposicionista desafiante | conteo ítems ≥3 en p180-190 (máx 11) | ≥4 sintomático; + p191≥2 (impacto) y p192==1 (actual) → `gravedad_2` |
| Trastorno alimentario (SCOFF-like) | `f(193,197)` | ≥2 → `gravedad_2`; sub-clasifica en bulimia/anorexia restrictiva/anorexia purgativa/atracón por combinación EXACTA de p193-197 (si no calza ningún patrón exacto, cae en "no especificado") |
| Apoyo social percibido | `f(213,224)/12.0` (promedio) | 1–3 → `gravedad_1`; 3–5 → `gravedad_2`; >5 → `gravedad_3` (valores altos = **menos** apoyo, confirma que la polaridad correcta es la del código, no la de `documentacion_salud_mental.php` — ver discrepancia reportada en `03-cuestionario-salud-mental.md`) |

**Gravedad final**: `gravedad_retro` toma el nivel más alto entre 1-4 que se haya activado
(`gravedad_4` domina), y se traduce a texto vía
`$retros = ["EMA_prevencion","EMA_leve","EMA_moderado","EMA_grave","EMA_especial"]` indexado por
ese nivel (0 = ningún flag activado). `EMA_especial` es alcanzable **únicamente** por `p49==1`
(riesgo suicida inminente) — ninguna otra sección, por grave que sea, puede llegar a esa
categoría máxima.

## Cuándo se dispara cada variante

- **Al guardar** (`cuestionarios/guardar.php`): nunca — solo persiste el valor del cliente (ver
  arriba).
- **`recalcular_salud_mental.php`** (y sus 2 copias idénticas): manual, CLI, sobre **toda** la
  tabla `r_salud_mental_ema`, sin filtro de fecha/id — recorre absolutamente todos los registros
  cada vez que se ejecuta.
- **`php/metodos/panel/recalculo_mental.php`**: variante equivalente con logging detallado
  (`[timestamp] mensaje` por fila, contadores de OK/errores/saltadas), también solo CLI
  (`php recalculo_mental.php [--quiet]`), sin caller en el repo.
- **`php/metodos/panel/precalcular.php`** y **`precalcular_entidad.php`**: NO recalculan
  `puntuacion`/`id_retroalimentacion` — leen esa columna ya calculada (`id_retroalimentacion LIKE
  'EMA_grave'` etc.) para construir tablas resumen que alimentan al panel administrativo
  (`09-panel-administrativo.md` cubre el detalle; aquí solo se confirma la dependencia). Es decir:
  el panel de "casos detectados" hereda directamente cualquier inexactitud de
  `id_retroalimentacion` si el recálculo por lotes no se ha corrido. `precalcular.php` en
  particular consulta explícitamente `SELECT id FROM r_salud_mental_ema WHERE p49 = 1` — el propio
  panel administrativo ya sabe que p49 es el ítem crítico de riesgo suicida y lo usa para armar
  una vista de casos, independientemente de si `id_retroalimentacion` está actualizado o no (esto
  mitiga parcialmente el problema de integridad para ESTE ítem específico, ya que se relee p49
  crudo en vez de confiar en el resumen — pero no protege ninguna otra sección).
  Ambos scripts también son CLI-only sin caller visible en el repo.

## Hallazgos de seguridad/calidad

1. **Crítico — integridad del dato clínico**: `guardar.php` persiste `puntuacion`,
   `puntuacion_retro` e `id_retroalimentacion` (incluida la categoría de riesgo suicida
   `EMA_especial`) directamente desde `$_POST`, sin recomputar ni validar server-side, y sin
   verificar que `id` corresponda a la sesión activa. Cualquiera que edite la petición HTTP puede
   falsificar su propio nivel de riesgo (incluido ocultar riesgo suicida real) o el de otra
   persona, y el panel administrativo (`precalcular_entidad.php`) confía en ese valor para sus
   reportes agregados salvo que alguien corra el recálculo manual después.
2. **Alto**: el recálculo autoritativo (`recalcular_salud_mental.php`) no tiene ningún trigger
   automático encontrado en el repo (ni cron, ni hook de guardado, ni botón de panel) — es
   puramente manual vía CLI según su propio comentario, que además dice textualmente "o desde
   navegador (proteger después)", reconociendo que si se expone por HTTP no tiene control de
   acceso.
3. La sección de PCL-5 nunca compara la suma `f(17,26)` contra ningún umbral — el criterio real
   de gravedad para estrés postraumático usa solo duración (p25) e interferencia (p26), no el
   puntaje PCL-5 estándar. Puede ser una decisión clínica deliberada, pero vale la pena
   confirmarla con el equipo clínico ya que se desvía del uso convencional del instrumento.
4. Credencial de root de MySQL hardcodeada de forma **redundante** en al menos 2 archivos más
   (`php/metodos/panel/recalculo_mental.php`, `php/metodos/panel/precalcular_entidad.php`), cada
   uno con su propia conexión `new mysqli(...)` en vez de reusar `php/metodos/conect.php` — en
   estos dos archivos el campo de contraseña sí es el placeholder saneado en origen
   (`[CONTRASENA_DE_ROOT]`, ver corrección en `00-indice-y-arquitectura-general.md`), no un valor
   real; no se reproduce aquí de todas formas.
5. La clasificación de trastorno alimentario por patrón exacto de 4-5 booleanos es frágil: fuera
   de los 4 patrones contemplados, cualquier otra combinación con `f(193,197)>=2` cae en
   "no especificado" — no es un bug, pero limita la utilidad clínica de la subclasificación.
