# Motor genérico de cuestionarios

Cubre: `cuestionarios/cuestionario.php`, `cuestionarios/guardar.php`, `cuestionarios/conect.php`,
`cuestionarios/condiciones.js`, y los 17 archivos de `php/preguntas/`.

Este es el motor **reutilizable** que arma y guarda los 3 cuestionarios reales (salud física,
salud mental, salud alimentaria) y también el módulo demo. Los módulos concretos (documentados en
`02-04-*.md`) no dibujan HTML por sí mismos: preparan variables y hacen `require` a
`cuestionario.php`, que es el que realmente genera el HTML — incluidos los 4 patrones de widget
(radio, checkbox multi-opción, par de botones Sí/No `brads/bradn`, tabla Snellen) que ya se habían
reconstruido manualmente en esta conversación a partir de los HTML exportados. Aquí se documenta
el lado servidor que los produce.

## `cuestionarios/conect.php` (1 archivo trivial)

Solo hace `require_once '../php/metodos/conect.php'` — no tiene lógica propia. La conexión real
(`$ema`, mysqli, credencial hardcodeada) vive en `php/metodos/conect.php` y ya está documentada/
señalada como hallazgo en `00-indice-y-arquitectura-general.md`; no se repite aquí.

## `cuestionarios/cuestionario.php` — el renderer

**Contrato de entrada** (variables que el módulo que lo incluye debe definir *antes* de hacer
`require`, no se declaran en este archivo):

| Variable | Uso |
|---|---|
| `$consulta` | Query SQL completa (string) que trae las filas de preguntas a renderizar, una fila por pregunta, columnas mínimas: `id, pregunta, ayuda, tipo` y, según el tipo, `respuesta, valor_respuesta, extras, unidades, min, max` (ver tabla de tipos abajo). |
| `$base_resultados` | Nombre de la tabla de resultados destino (`r_salud_fisica_ema`, `r_salud_mental_ema`, `r_salud_alimentaria_ema`) — se usa también para decidir el título ("Salud Física/Mental/Alimentaria") y se manda tal cual como `$_POST['cuestionario']` a `guardar.php`. |
| `$nombre_modulo` | Slug del módulo (`salud_fisica_ema`, etc.) — decide el mensaje/redirect final y si se registra en `a_modulos_ema`. |
| `$num_preguntas` | Total de preguntas del módulo — usado por `guardar.php` para saber hasta qué `pN` iterar al leer el POST. |
| `$ids_instrucciones`, `$indices_instrucciones` | Lista de IDs de pantallas de instrucción intercaladas (ver abajo). |
| `$id_inputs` | Array de nombres de campo que se inyectan como `<input type="hidden" value="0">` extra al final del form (mecanismo para garantizar que ciertos campos siempre viajen en el POST aunque su pregunta no se haya mostrado). |
| `$id_consultas` | Array de pares `[nombre, valor]` — permite precargar en el form (como hidden) respuestas de OTRO cuestionario ya contestado, o datos de perfil del usuario. |
| `$id_input_retro` | Nombre del campo hidden de retroalimentación específico del módulo. |
| `$ruta_condiciones` | Ruta al `*_condiciones.js` propio del módulo (se carga junto con el `condiciones.js` genérico). |

**Flujo de renderizado:**
1. `session_start()`, arma o recupera `$id` (si no viene por `$_GET['id']`, genera uno con
   `md5(fecha + rand)` — es el identificador de "intento de cuestionario", no el ID de usuario).
2. Ejecuta `$consulta` contra `$ema` y recorre el resultset con `mysqli_fetch_array` en un
   `while`.
3. Por cada fila `$c`, imprime un `<div id="p{id}" style="display:none">` con el enunciado
   (`$c['pregunta']`, trim vía la función local `t()`), un ícono de ayuda opcional (modal Bootstrap
   si `$c['ayuda']` no está vacío), y despacha el **cuerpo de la pregunta** según `$c['tipo']`
   incluyendo el archivo correspondiente de `php/preguntas/` (tabla de dispatch abajo). El `<div>`
   se genera SIEMPRE oculto (`display:none`) — la visibilidad la controla en tiempo de ejecución
   `condiciones.js` + el `*_condiciones.js` del módulo, no PHP.
4. Si el módulo definió `$ids_instrucciones`, intercala divs `id="inst{N}"` con texto leído de la
   tabla `introducciones` (columnas `id`, `instruccion`) — pantallas de instrucciones entre
   bloques de preguntas.
5. Al final del `<form id="Cuestionario">`: botones `#sigue`/`#sigue_inst` (ocultos por default),
   hidden `#pregunta_actual`, y carga **dos** scripts de condiciones: el genérico
   `cuestionarios/condiciones.js` y el específico `$ruta_condiciones` del módulo — ambos con
   cache-busting `md5(fecha)` (mismo patrón "nunca cachea" que los CSS globales).
6. Inicializa la primera pantalla visible con un `$(document).ready(...)` inline: muestra la
   primera instrucción si existe, si no, muestra `#p1` directo.
7. Inyecta los hidden extra de `$id_inputs` y `$id_consultas`, más los genéricos
   `id_retroalimentacion`, `puntuacion`, `puntuacion_retro`, `retro_final` (calculados client-side
   por el `*_condiciones.js` del módulo durante la navegación, no aquí).
8. Pantalla final `#fin` (oculta): mensaje distinto si el módulo es `salud_fisica_ema` ("continúa
   a salud mental") vs cualquier otro ("termina y ve tu resultado"), con botón `#guarda`.
9. Handler de `#guarda`: arma `FormData` de todo el `<form>` y hace POST AJAX a
   `cuestionarios/guardar.php`. En éxito, redirige por `location.replace(...)` — el destino está
   **hardcodeado por nombre de módulo** dentro del propio PHP (si `salud_fisica_ema` → siempre a
   `usuario.php?cuestionario_por_responder=saludm...`; cualquier otro módulo → siempre a
   `usuario.php` sin parámro). Hay un bloque comentado (`/* ... */`) que sugiere que en algún
   momento existió lógica para encadenar salud_mental → salud_alimentaria → `plato.php`, pero está
   **deshabilitada en el código actual** — actualmente CUALQUIER módulo que no sea
   `salud_fisica_ema` termina en `usuario.php` a secas. Confirmar con el equipo si esto es
   intencional o una regresión.

### Tabla de dispatch tipo → archivo → patrón HTML

| `$c['tipo']` en BD | Archivo incluido | Qué renderiza | Patrón ya conocido |
|---|---|---|---|
| `Dicotomica` | `dicotomica.php` | Par de botones (usa `$c['respuesta']` split por `,` como los 2 labels, normalmente "Sí"/"No") con `id="brads{id}"`/`id="bradn{id}"`, hidden `pr{id}` | El patrón brads/bradn que ya conocíamos |
| `Likert` | `likert.php` | **Slider continuo 0–10** (bootstrap-slider), anclas de texto tomadas de `$c['valor_respuesta']` separado por `@` | Es el slider "nivel de salud" (p6 en salud física) — OJO: "Likert" aquí NO es un radio-group de opciones discretas, es el slider |
| `Abierta` | `abierta.php` | `<input type="text">` libre | — |
| `Numero` | `numero.php` | `<input type="number">` con `min`/`max`/`unidades` de la fila | Peso/estatura/edad-de-evento |
| `Opciones` | `radio_opciones.php` | Radio group, `value` = `$c['valor_respuesta']` explícito por opción (split `,`) | Patrón sexo/menstruación (valores arbitrarios como `2,1,0` o `1,0,-1`) |
| `OpcionesA` | `radio_opcionesa.php` | Radio group, `value` = índice posicional 0-based (ignora `valor_respuesta`, aunque lo lee — variable sin usar) | — |
| `OpcionesE` | `radio_opcionese.php` | Radio group, `value` = índice 1-based, soporta "extras" (textarea "Especifique" si el valor elegido está en `$c['extras']`) | Patrón identidad de género con "Otra forma" |
| `OpcionesM` | `opcionesm.php` | **Checkbox** group, `value` de `$c['valor_respuesta']` (split `,`), sin extras | Ver mecanismo de exclusividad abajo |
| `OpcionesME` | `opcionesme.php` | Checkbox group igual que OpcionesM + soporte de "extras" (textarea) | Patrón pronombres ("Otro" → especificar) |
| `Fecha` | `fecha.php` | `<input type="date">` | — |
| `Duracion` | `duracion.php` | **Ver hallazgo de calidad abajo** — no renderiza una pregunta | — |
| `Visual` | `visual.php` | Tabla de agudeza visual **Snellen** (`.snellen[data-acuity]`) | El widget que ya conocíamos de p25/p26 en salud física |
| `OrdenarE` | `ordenare.php` | Lista arrastrable (SortableJS por CDN) para ordenar por preferencia, con opción de agregar un ítem propio | No visto antes en el HTML ya analizado — módulo que lo use queda pendiente de identificar en 02-04 |

**Mecanismo de exclusividad en checkboxes (`OpcionesM`/`OpcionesME`)**: cada opción cuyo
`valor_respuesta` es exactamente `1` se trata como "normal" (multi-seleccionable, incrementa un
contador hidden `pr{id}`). Cualquier opción con un `valor_respuesta` distinto de `1` actúa como
**exclusiva**: al marcarla, desmarca todas las demás del grupo y pone el contador en 0 (es el
mecanismo real detrás de opciones tipo "Ninguna de las anteriores").

### Archivos de `php/preguntas/` NO usados por el dispatcher actual

`opciones.php`, `opcionesa.php`, `opcionese.php` (variantes `<select>` dropdown de `Opciones`/
`OpcionesA`/`OpcionesE` — casi idénticas a sus contrapartes `radio_*.php` pero como `<select>` en
vez de radio group) e **`id.php`** (captura un "número de cuenta" en texto libre con nota de
"será encriptado") existen en el directorio pero **`cuestionario.php` nunca los referencia**. No
se pudo determinar en esta sección si los usa otro dispatcher (p. ej. `demo/cuestionario_demo.php`
o `sandbox_cuestionario.php`, fuera de este alcance) o si son código muerto/legado. Señalar como
pregunta abierta para quien documente `demo/` (sección 06) o `sandbox` (sección 16).

## `cuestionarios/condiciones.js` — librería de branching compartida

Funciones helper globales usadas por el `*_condiciones.js` de cada módulo (no incluidas aquí, se
documentan en 02-04):

- **`g(x)`** — lee `#pr{x}` como entero (0 si vacío) — valor actual de la pregunta x.
- **`g_o(x,y)`** — lee si el checkbox `#pr{x}_o{y}` está marcado (0/1).
- **`f(x,y)`** — suma `#pr{i}` para i en [x,y] — usado para sumar escalas tipo PCL-5/GAD-7/PHQ-9
  por rango de preguntas.
- **`N("a+b+c")`** — suma los valores de una lista arbitraria de ids de campo separados por `+`
  (para sumas que no son un rango contiguo).
- **`siguiente_pregunta()`** — lee `#siguiente` (índice destino), oculta nada, muestra
  `#inst{n}` o `#p{n}` según cuál exista, actualiza `#pregunta_actual`.
- **`siguiente_instruccion()`** — oculta la instrucción actual, y o bien arranca el flujo
  (`siguiente===0` → muestra `#p1`) o bien muestra `#p{siguiente}` y prepara el puntero de la
  *siguiente* instrucción (`#siguiente_inst = siguiente+1`).

Ambas funciones son debugueables por consola vía `DEBUG_CONDICIONES = true` (logs con prefijo
`[condiciones]`) — queda **activado por defecto en producción**, no es solo modo desarrollo (ver
hallazgo de calidad).

El patrón real de navegación (qué pregunta sigue a cuál, qué condición dispara qué) vive
enteramente en el `*_condiciones.js` de cada módulo — este archivo solo da las primitivas.
Confirma lo que ya sabíamos: al abrir los HTML exportados standalone sin este script cargado,
todas las preguntas quedaban visibles porque nada llamaba a estas funciones para ocultarlas.

## `cuestionarios/guardar.php` — persistencia

Recibe el `FormData` completo por POST (`fetch`/`$.ajax` desde `cuestionario.php`). Flujo:

1. Sanea `$_POST['cuestionario']` y `$_POST['nombre_modulo']` con una whitelist de caracteres
   (`[^a-zA-Z0-9_]` removido) — **no** contra una lista real de tablas permitidas (ver hallazgo
   crítico abajo).
2. Arma dinámicamente listas de columnas/valores: los 6 campos fijos
   (`id, duracion, fecha, id_retroalimentacion, puntuacion, puntuacion_retro`) más, para cada
   `p{i}` de `1` a `num_preguntas`: el valor simple si existe, más `p{i}_o{j}` para
   `j` de `1` a `$_POST["p{i}_num_opciones"]` (checkboxes, castea a `float`, si es negativo lo
   fuerza a `1`), más `p{i}e` (texto "especifique") si existe.
3. `DELETE FROM {tabla} WHERE id = {id}` seguido de `INSERT INTO {tabla} (...) VALUES (...)`
   dentro de una transacción (`begin_transaction`/`commit`/`rollback`) — es decir, cada guardado
   reemplaza por completo el registro anterior con el mismo `id` de intento (no hay historial de
   revisiones).
4. Si el módulo es `salud_mental_ema` o `salud_fisica_ema` (comparación exacta, **sí** whitelisted
   aquí a diferencia del insert principal), hace upsert en `a_modulos_ema` (`id`) y pone la
   columna con el nombre del módulo en `0` — probablemente un flag de "módulo pendiente de
   recálculo", cruzar con `12-recalculo-y-scoring.md`.
5. Si `$_POST['nombre_modulo'] === 'tamizaje_corto'` hace `require 'activacion_modulos.php'` —
   **este archivo no existe en el árbol de `ema_dgaco/html/cuestionarios/`** que se auditó (ni en
   ninguna otra ruta buscada). O es un módulo (`tamizaje_corto`) que ya no está en producción, o
   falta en este export — señalar como hallazgo.
6. Errores: rollback + `error_log(...)` (no se expone detalle al cliente, solo "Error" plano) —
   correcto desde el punto de vista de no filtrar información, pero dificulta debug remoto sin
   acceso a logs del servidor.

## Hallazgos de seguridad/calidad

- **Crítico — inyección de identificador de tabla en `guardar.php`**: `$_POST['cuestionario']`
  solo se sanea a `[a-zA-Z0-9_]` (elimina caracteres peligrosos) pero **no se valida contra una
  lista blanca de tablas de cuestionarios reales**. Como el nombre resultante se usa tal cual en
  `DELETE FROM \`$tabla\` WHERE id = ...` e `INSERT INTO \`$tabla\` (...)`, cualquier cliente que
  hable directo con el endpoint (sin pasar por el frontend) puede mandar `cuestionario` apuntando
  a **cualquier tabla de la base `ema` cuyo nombre pase el filtro alfanumérico**, y — si esa tabla
  tiene una columna `id` y columnas cuyos nombres calcen con `p1..pN`/`duracion`/`fecha`/etc. —
  borrar e insertar filas ahí. Aun si la mayoría de tablas no calzan exactamente, el patrón es
  "sanear caracteres" en vez de "verificar contra whitelist conocida", que es la práctica insegura
  clásica para identificadores dinámicos SQL (no parametrizables por placeholders). Recomendación:
  mapear `nombre_modulo`/`cuestionario` contra un array fijo de tablas permitidas antes de
  interpolar.
- **Nombres de columna dinámicos sin whitelist real**: el número de opciones por pregunta
  (`p{i}_num_opciones`) es enteramente controlado por el cliente — nada valida que corresponda al
  número real de opciones que esa pregunta tiene en la BD, permitiendo intentar escribir en
  columnas `p{i}_o{j}` arbitrarias mientras existan en la tabla destino.
- **`sql_mode` sin modo estricto** (heredado de `conect.php`, ya señalado en `00-indice`): permite
  inserts con truncamiento/tipos implícitos silenciosos.
- **`Duracion` (tipo de pregunta) está roto/es código muerto peligroso**: `php/preguntas/duracion.php`
  no renderiza ningún control de respuesta — solo repite el hidden global `id="duracion"` y su
  `setInterval`. Si alguna pregunta real tuviera `tipo = 'Duracion'`, generaría un `id` HTML
  duplicado (inválido) y un segundo timer compitiendo con el del formulario. No se determinó en
  esta sección si algún módulo real usa este tipo — revisar en 02-04.
- **`activacion_modulos.php` referenciado pero ausente** en este export, para el módulo
  `tamizaje_corto` — posible dependencia rota o módulo descontinuado sin limpiar la referencia.
- **`DEBUG_CONDICIONES = true` hardcodeado** en `condiciones.js` — logging de debug queda activo
  en producción (`console.log` con cada cambio de pregunta) por defecto; no es sensible per se
  pero es ruido/huella evitable.
- **Redirección post-guardado hardcodeada con salto de módulo posiblemente roto**: la cadena
  salud_fisica → salud_mental → salud_alimentaria → plato parece haber existido (bloque comentado
  en `cuestionario.php`) pero hoy cualquier módulo que no sea `salud_fisica_ema` cae directo a
  `usuario.php`. Confirmar si `salud_alimentaria_ema` y `plato.php` se disparan por otro medio
  (cruzar con `04-cuestionario-salud-alimentaria.md` y `08-plato-nutricion.md`).
- Nada en este motor escapa `$c['pregunta']`/`$c['ayuda']`/`$c['respuesta']` con `htmlspecialchars`
  antes de imprimirlos — si esos textos vinieran alguna vez de entrada no controlada (no es el
  caso típico, son contenido editorial de los cuestionarios, pero vale la nota) habría XSS
  almacenado. Bajo riesgo real dado que el contenido lo carga el equipo administrador, no usuarios
  finales.
