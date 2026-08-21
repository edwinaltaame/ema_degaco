# Módulo: Plato del bien comer / generador de menú-ejercicio-sueño

Fuentes: `plato.php` (892 líneas), `admin_plato.php` (800), `guardar_plato.php` (109),
`debug_plato.php` (122), `alimentos/` (`alimentos_crud.php`, `alimentos.json`, `generar_imagen.php`,
`img/`), `api/generateMenu.php`, `api/generateWorkout.php`, `api/generateSleepRoutine.php` +
JSON de fallback.

**No confundir con el cuestionario "Salud Alimentaria" (22 preguntas, `04-cuestionario-salud-alimentaria.md`)**:
esa sección ya investigó y descartó con grep cualquier vínculo funcional entre ambos — se
reconfirma aquí desde el lado del generador: ninguno de los 3 archivos `api/generate*.php` ni
`plato.php` referencia `cs_salud_alimentaria_ema` ni `r_salud_alimentaria_ema`. Son dos features
independientes que solo comparten la palabra "alimentaria" en el nombre.

## 1. `plato.php` — armador interactivo de plato (estudiante)

Página standalone (no reutiliza `php/head.php`, tiene su propio `<head>` minimalista) que simula
armar visualmente un plato de comida por click, para **5 tiempos de comida**: desayuno, colación
matutina (opcional), comida, colación vespertina (opcional), cena.

- Carga el catálogo completo (`alimentos/alimentos.json`) embebido inline como `var CATALOGUE = <?= $alimentosJson ?>`
  — sin llamada AJAX, todo el catálogo viaja en el HTML inicial.
- Todo el armado (agregar/quitar alimentos al plato o vaso, avanzar de tiempo de comida, calcular
  posiciones circulares de los íconos sobre el plato) ocurre **100% en el cliente**, en JS puro sin
  jQuery — no hay persistencia intermedia, solo al final.
- Al terminar los 5 tiempos, un POST único a `guardar_plato.php` con todos los items acumulados.
- **Identidad del usuario**: `$userId = $_GET['id']` (saneado a alfanumérico) tiene prioridad sobre
  `$_SESSION['cuenta']`; si ninguno existe, genera un `anon_<hash>` aleatorio. **No hay verificación
  de que el `id` de la URL corresponda al usuario de la sesión actual** — ver hallazgo de seguridad
  abajo.
- Al guardar con éxito, redirige a `gracias.php`.

## 2. `guardar_plato.php` — persistencia

Recibe el JSON armado por `plato.php` vía `fetch(... 'guardar_plato.php', {method:'POST', body: JSON...})`.

- Valida `id` con regex `^[a-zA-Z0-9]{1,40}$` y que `items` sea un array no vacío.
- **Sí usa prepared statements** (`$ema->prepare(...)->bind_param(...)`) — a diferencia del patrón
  general de la app (ver `18-seguridad-y-notas.md`), este archivo concreto está bien defendido
  contra inyección SQL.
- Auto-crea la tabla `r_salud_alimentaria_plato_ema` si no existe (`CREATE TABLE IF NOT EXISTS`) y
  migra el esquema sobre la marcha (`ALTER TABLE ... ADD COLUMN IF NOT EXISTS tiempo`) — patrón de
  "migración perezosa" poco común, funciona pero significa que el esquema real de esta tabla vive
  solo en este archivo PHP, no en ningún `.sql` versionado.
- Inserta un registro por cada alimento/bebida de cada tiempo de comida (una fila por item, no un
  JSON agregado) dentro de una transacción; si un tiempo fue "omitido" (colaciones opcionales),
  inserta una fila centinela con `alimento_id = '_skip_'`.
- Columnas: `id, fecha, tiempo, destino('plato'|'vaso'), alimento_id, alimento, variante, peso_g, kcal, prot, grasa, carb`.

**Hallazgo de seguridad — IDOR (Insecure Direct Object Reference)**: ni `plato.php` ni
`guardar_plato.php` verifican que el `id` recibido coincida con `$_SESSION['cuenta']` del usuario
autenticado. Cualquiera que conozca o adivine un número de cuenta puede:
- Abrir `plato.php?id=<cuenta_ajena>` y ver/armar un plato "como si fuera" esa persona.
- Enviar directamente un POST a `guardar_plato.php` con `id` de otra persona y datos nutricionales
  arbitrarios, sin pasar por la UI ni por sesión alguna — no hay CSRF token ni verificación de
  origen.
El impacto es de integridad de datos (contaminar el registro alimentario de otra persona), no de
confidencialidad grave (los datos guardados no son más sensibles que "qué comió"), pero sí
compromete la validez de cualquier análisis nutricional posterior si se explota.

## 3. `debug_plato.php` — endpoint de diagnóstico expuesto sin control de acceso

Ejecuta, contra la base de datos **real** de producción y sin ningún chequeo de sesión/privilegio,
una batería de pruebas paso a paso (conectar, `CREATE TABLE`, `ALTER TABLE`, `begin_transaction`,
`prepare`, `bind+execute` con el primer item recibido, `rollback`) y devuelve cada resultado en
JSON, incluyendo `$ema->server_info` (versión del motor MySQL). Tiene `display_errors=1` y
`error_reporting(E_ALL)`, por lo que cualquier excepción no controlada mostraría detalles internos
(rutas, mensajes de MySQL) directamente en la respuesta.

Mismo patrón de "script de depuración olvidado en producción, sin autenticación" ya identificado en
`php/dgae.php` (sección `11-autenticacion-y-alta.md`) — es un patrón recurrente en esta app, no un
caso aislado.

## 4. `admin_plato.php` — panel de administración del catálogo

Sí está correctamente protegido: `session_start()` + `if (($_SESSION['privilegios'] ?? -1) != 5) { header("Location: index.php"); exit; }`.
El propio comentario de cabecera documenta la tabla completa de niveles de privilegio de la app —
información transversal útil para el resto de esta documentación:

| Nivel | Rol | Página asociada |
|---|---|---|
| 0 | Usuario / Estudiante | `usuario.php` |
| 1 | Administrador general | `panel.php` |
| 2 | Atención / Personal médico | `atencion.php` |
| 3 | Admin de overrides | `admin_overrides.php` |
| 4 | Admin de plantel / entidad | `panel.php` |
| 5 | Admin de alimentos | `admin_plato.php` |

Es una SPA embebida (HTML+CSS+JS en el mismo archivo) para gestionar categorías/items/variantes del
catálogo de alimentos, consumiendo `alimentos/alimentos_crud.php` como API (CRUD completo:
`save_all`, `add_item`, `edit_item`, `delete_item`, `add_category`, `edit_category`,
`delete_category`).

## 5. `alimentos/alimentos_crud.php` — API del catálogo

- `GET` (sin autenticación) → devuelve `alimentos.json` completo tal cual — aceptable, es un
  catálogo nutricional público, no datos personales.
- Cualquier `POST` (todas las acciones de escritura) exige `$_SESSION['privilegios'] == 5` antes de
  tocar el archivo — correctamente gateado, a diferencia de otros endpoints de esta app.
- Persiste directo a un archivo JSON en disco (`alimentos.json`), no a base de datos — todo el
  catálogo de alimentos vive fuera de MySQL.

## 6. `alimentos/generar_imagen.php` — gestor de imágenes del catálogo

El nombre sugiere generación de imágenes por IA, pero **la generación está deshabilitada**: el
propio comentario de cabecera explica que el backend de IA de esta instalación es un modelo local
Ollama de solo texto (`gemma3:270m`), incapaz de generar imágenes. El endpoint solo sirve para (a)
confirmar si una imagen ya existe en `alimentos/img/` y (b) borrar imágenes. Actualmente hay 48
PNGs en `alimentos/img/` (subidos manualmente, según indica el propio comentario del código).

**Hallazgo de seguridad — cuenta hardcodeada con privilegio especial fuera del sistema de roles**:
la acción `delete_all` (borra TODAS las imágenes del catálogo de un golpe) no exige
`privilegios == 5` como el resto del archivo — exige en su lugar `$_SESSION['cuenta'] === '306070211'`,
un número de cuenta específico hardcodeado en el código fuente (aparentemente la cuenta de
desarrollo/pruebas del autor). Es una puerta de acceso especial fuera del sistema normal de roles:
si esa cuenta se comparte, se filtra, o simplemente ese número de cuenta real inicia sesión con
`privilegios` distinto de 5 por cualquier otra razón, igual conserva la capacidad de borrado
masivo. Recomendable mover este control al mismo esquema de `privilegios` que el resto de la app.

## 7. Generadores IA (`api/generateMenu.php`, `generateWorkout.php`, `generateSleepRoutine.php`)

**Cómo funciona el generador — respuesta directa a la pregunta original**: no son reglas fijas ni
llaman a un servicio de IA en la nube. Los tres hacen un `curl` a un **Ollama local**
(`http://127.0.0.1:11434` por defecto, configurable vía variables de entorno `OLLAMA_HOST`,
`OLLAMA_MODEL`, `OLLAMA_API_KEY`), usando el modelo `qwen2.5:3b` para menú y rutina de ejercicio.
Cada endpoint:

1. Recibe `{ "prompt": "texto libre del usuario" }` por POST (viene de `usuario/menu.php`,
   `usuario/ejercicio.php`, `usuario/sueno.php` respectivamente — confirmado por grep).
2. Sanea el prompt (quita bytes nulos, lo acota a 4000 caracteres).
3. Arma un `system prompt` fijo en español (ej. "Eres nutriólogo mexicano que crea dietas
   personalizadas...") que fuerza una estructura JSON exacta vía `format` (JSON Schema de Ollama,
   "salida estructurada").
4. Llama a Ollama vía `curl`, con `temperature=0.4` para estabilidad del JSON.
5. Limpia fences de markdown (```json) por si el modelo los agrega, y valida que el resultado sea
   JSON parseable antes de devolverlo; si algo falla, responde `502` con un mensaje de error
   genérico (no expone el error interno de Ollama al cliente).
6. Si Ollama no está disponible, el frontend (`usuario/menu.php`/`ejercicio.php`/`sueno.php`) cae
   en los JSON de fallback (`api/defaultMenu.json` 37 líneas, `defaultWorkout.json` 28,
   `defaultSleep.json` 52) con contenido fijo pre-escrito (ej. un menú mexicano de ejemplo con
   desayuno/comida/cena y kcal ya calculadas) — no se confirmó en este archivo si ese fallback lo
   dispara el JS del lado del cliente o si nunca se referencian desde PHP; están en `api/` como
   archivos estáticos servibles directo por URL.

**Hallazgo de seguridad — endpoints de IA sin autenticación**: ninguno de los 3 archivos
(`generateMenu.php`, `generateWorkout.php`, y previsiblemente `generateSleepRoutine.php`, mismo
patrón) valida `$_SESSION` de ninguna forma — quien conozca la URL puede invocarlos directamente
sin haber iniciado sesión, consumiendo cómputo del Ollama local con un `prompt` arbitrario de hasta
4000 caracteres (dentro de las restricciones del `system prompt` fijo, pero aun así representa un
vector de abuso/costo de cómputo sin control de acceso ni límite de tasa). No se encontró ninguna
credencial hardcodeada — `OLLAMA_API_KEY` se lee de entorno con default vacío, correcto.

## Hallazgos de seguridad/calidad (resumen para `18-seguridad-y-notas.md`)

1. **IDOR en `plato.php`/`guardar_plato.php`**: el `id` de usuario no se valida contra la sesión —
   cualquiera puede leer/escribir el plato de otra cuenta conociendo su número de cuenta.
2. **`debug_plato.php` sin control de acceso**, ejecuta operaciones reales contra la BD de
   producción y expone `server_info` + errores detallados — mismo patrón que `php/dgae.php`.
3. **Cuenta hardcodeada (`306070211`) con privilegio especial de borrado masivo** en
   `generar_imagen.php`, fuera del sistema estándar de `privilegios`.
4. **Endpoints `api/generate*.php` sin autenticación** — abuso potencial de cómputo del modelo IA
   local sin límite de tasa.
5. Punto positivo a destacar: `guardar_plato.php` sí usa prepared statements y transacciones
   correctamente — no todo el código de esta app comparte el mismo patrón inseguro de queries.
