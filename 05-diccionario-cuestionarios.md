# Diccionario de Cuestionarios (`diccionario_cuestionarios.php`, 456 líneas)

## Propósito

Página administrativa de solo lectura que genera, en una sola tabla HTML filtrable/buscable
(client-side, sin recargar), el catálogo completo de preguntas de **todos** los cuestionarios
existentes en la base — no solo los 3 módulos EMA activos (salud física/mental/alimentaria), sino
cualquier tabla de definición que exista en la BD `ema`. Incluye botón de impresión (con CSS
`@media print` dedicado) — está pensada como documento de referencia imprimible para el equipo
clínico/administrativo, es decir: **este archivo es, en la práctica, el equivalente “oficial”
dentro de la propia app a lo que estamos construyendo en `ema_degaco/`**, aunque solo cubre
estructura de preguntas (no lógica de branching, scoring, ni el resto de la aplicación).

## De dónde saca los datos

No lee los archivos `*_cuestionario.php` de cada módulo ni ningún JSON/config — lee **directo de
la base de datos**, de forma completamente dinámica:

1. `SHOW TABLES FROM ema LIKE 'cs_%'` — descubre todas las tablas de definición de preguntas por
   convención de nombre (prefijo `cs_`). Esto confirma la convención de nombres que los módulos
   02-04 deben usar: cada cuestionario tiene una tabla `cs_{nombre_modulo}` con las preguntas, y
   una tabla `r_{nombre_modulo}` con las respuestas (esta última ya la conocíamos por
   `cuestionario.php`/`guardar.php` vía `$base_resultados`).
2. Por cada tabla `cs_*` encontrada, `SELECT * FROM \`$tabla\` ORDER BY id` — trae todas sus filas.
3. Columnas leídas de cada fila (y por tanto, **esquema confirmado de las tablas `cs_*`**):
   `id`, `tipo`, `pregunta`, `seccion`, `respuesta`, `valor_respuesta`, `extras`. La columna
   `seccion` no se usaba en `cuestionario.php`/`php/preguntas/*` (motor de renderizado, ver
   `01-motor-cuestionarios.md`) — solo aparece aquí, como metadato puramente informativo/de
   agrupación visual.

No toca las tablas `r_*` (respuestas) en absoluto — es puramente un diccionario de la
**definición** de preguntas, no de datos capturados.

## Interpretación de valores por tipo (replica la lógica de `01-motor-cuestionarios.md`)

Este archivo reimplementa en PHP, de forma independiente, la misma lógica de interpretación de
`respuesta`/`valor_respuesta`/`extras` que ya vive en `php/preguntas/*.php` — es decir, **hay dos
lugares que "saben" cómo decodificar cada tipo de pregunta**: el motor de renderizado (que dibuja
el widget) y este diccionario (que solo describe qué significa cada valor). Confirma, de forma
independiente y consistente, lo ya documentado en `01-motor-cuestionarios.md`:

- `Dicotomica`: valor `1` = primera opción de `respuesta` (default "Sí"), `0` = segunda (default
  "No").
- `Likert`: rango `0-10`, más las anclas de texto de `valor_respuesta` separadas por `@`.
- `Opciones`/`OpcionesA`/`OpcionesE`/`OpcionesM`/`OpcionesME`: itera `respuesta` (separado por
  `,`) y resuelve el valor de cada opción con la MISMA regla que el motor real: `OpcionesE` usa
  índice 1-based fijo; las demás usan `valor_respuesta[i]` si existe, si no el índice 0-based.
  Nota: aquí también asume que `respuesta` viene separado por coma (`,`) para estos tipos, aunque
  en `01-motor-cuestionarios.md` documentamos que `opcionesm.php`/`opcionesme.php` (los que
  realmente renderizan checkboxes) parten `respuesta` por `@`, no por `,` — **posible
  inconsistencia entre el separador que usa el motor real y el que asume este diccionario para
  esos dos tipos específicos**; si una pregunta `OpcionesM`/`OpcionesME` tiene comas dentro del
  texto de una opción, el diccionario la partiría distinto a como realmente se renderiza.
- `Abierta`/`Numero`/`Fecha`: sin tabla de valores, solo una nota descriptiva genérica.
- `orden` (nótese minúscula, sin el sufijo `E` de `OrdenarE`) e `id`: casos contemplados en el
  filtro de tipo del `<select>` de la UI y en el switch de valores, pero con el nombre en
  minúsculas y sin el `E` — **no calzan con los valores reales `OrdenarE`/`Id` usados en
  `01-motor-cuestionarios.md`/`cuestionario.php`** (la comparación es con `strtolower(trim(...))`,
  así que `'OrdenarE'` en minúsculas da `'ordenare'`, que tampoco es igual a `'orden'`). Es decir:
  **las preguntas tipo `OrdenarE` NO caen en ninguna rama de interpretación de valores aquí** (van
  al `else` genérico "-"), aparente descuido al no haber actualizado este diccionario cuando se
  agregó el tipo `OrdenarE` al motor.

## UI / filtros

Todo client-side con JS plano (`filtrarTabla()`): tres filtros combinables (cuestionario, tipo,
texto libre) que solo hacen `show/hide` de filas ya renderizadas en el servidor — no hay
paginación ni AJAX, la tabla completa (todas las preguntas de todos los `cs_*`) se manda en un
solo HTML. El `<select>` de tipos en la UI (`Dicotómica, Likert, Opciones, Opciones Múltiples,
Abierta, Número, Fecha`) está **incompleto** respecto a los tipos reales que reconoce el propio
switch de PHP debajo (`OpcionesA`, `OpcionesE`, `OpcionesME`, `OrdenarE`, `Id` no aparecen como
opciones de filtro, aunque si existieran en los datos sí se listarían y se les asignaría una
clase CSS de color).

## Control de acceso

```php
session_start();
$p = $_SESSION['privilegios'] ?? 0;
```

Esta es la única línea relacionada con permisos en todo el archivo — **`$p` se lee pero nunca se
usa** en ningún `if`/gate posterior. No hay ningún otro chequeo de sesión, rol o login visible en
este archivo. Ver hallazgo de seguridad abajo.

## Hallazgos de seguridad/calidad

- **Falta de control de acceso real (alto)**: el archivo lee `$_SESSION['privilegios']` como si
  fuera a usarlo para restringir la vista, pero la variable queda sin usar — no hay ningún
  `if ($p >= algo) { ... } else { redirect/die }`. Si `php/head.php` (incluido al inicio) tampoco
  fuerza autenticación (confirmado en `00-indice-y-arquitectura-general.md`: `head.php` solo
  carga assets, sin lógica de sesión), esta página de diccionario completo de todos los
  cuestionarios podría quedar accesible sin login válido o sin el privilegio adecuado a cualquiera
  que conozca la URL. Requiere confirmarse contra el mecanismo real de autenticación (fuera del
  alcance de esta sección — cruzar con `11-autenticacion-y-alta.md`), pero el propio código sugiere
  que la intención de gatear por privilegios existía y no se completó.
- **Duplicación de lógica de interpretación de tipos** respecto a `php/preguntas/*.php`: cualquier
  cambio futuro a cómo se interpretan `valor_respuesta`/`extras` en el motor real tiene que
  replicarse a mano aquí o el diccionario queda desactualizado (ya pasó, ver siguiente punto).
- **Diccionario desactualizado respecto al motor real** en al menos dos puntos: (1) posible
  desalineación de separador (`,` vs `@`) para `OpcionesM`/`OpcionesME`; (2) el tipo `OrdenarE`
  (agregado al motor con soporte completo, incluyendo lista arrastrable) no tiene rama de
  interpretación aquí y cae en "-" genérico, y tampoco aparece en el filtro de tipos de la UI.
- Sin riesgo de inyección SQL relevante: los únicos nombres de tabla dinámicos (`$tabla`) vienen
  de `SHOW TABLES ... LIKE 'cs_%'`, es decir del propio motor de BD, no de input de usuario.
