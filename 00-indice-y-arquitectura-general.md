# EMA (Examen Médico Activo) — Documentación técnica exhaustiva

Fuente auditada: `../ema_dgaco/html/` (primer versionado completo entregado el 2026-08-20).
Esta carpeta (`ema_degaco/`) es documentación generada por auditoría de código, no documentación
oficial del proveedor — cualquier duda sobre intención de negocio debe confirmarse con el equipo
que mantiene la app.

## Qué es EMA

"Examen Médico Activo" — plataforma web de la UNAM (dominio `app.ema.unam.mx`) operada
conjuntamente por la **Dirección General de Atención a la Salud** (DGAS — la misma organización
dueña de `app-dgas`/`app-dgas-front`, los otros dos repos de este proyecto) y la **Dirección
General de Atención a la Comunidad** (DGACO, de ahí el nombre de esta carpeta de origen
`ema_dgaco`). Contacto de soporte en el propio código: `ema@dgaco.unam.mx`. Autor original
identificado en metadatos HTML: Alejandro Bosch.

Permite a la comunidad universitaria: registrarse con datos institucionales, contestar 3
cuestionarios de tamizaje (salud física, salud mental, salud alimentaria), ver resultados y
recomendaciones personalizadas, y — del lado administrativo — a personal de salud dar
seguimiento clínico a casos detectados como de riesgo, recalcular puntajes, hacer búsquedas y
explorar los datos agregados vía un módulo de cubos OLAP.

## Stack técnico

- **PHP procedural clásico**, sin framework MVC. Cada `.php` en la raíz es una página completa
  (incluye su propio `php/head.php`/`php/foot.php`, arma HTML inline, y a menudo hace sus propias
  queries directo en el archivo).
- **MySQL vía `mysqli`** (no PDO), conexión global centralizada en
  `php/metodos/conect.php` (variable `$ema`), reutilizada por `require_once` en casi cada módulo.
  Modo estricto de SQL **desactivado explícitamente** (`SET SESSION sql_mode = ''`) — permite
  inserts con valores por defecto implícitos, señal de código antiguo/tolerante a datos
  incompletos. Credencial de conexión está hardcodeada en el archivo (root, host `127.0.0.1`,
  BD `ema`) — **corrección respecto a una nota anterior de este documento**: el campo de la
  contraseña no fue redactado por nuestras herramientas de lectura, es literalmente el texto
  `[CONTRASENA_DE_ROOT]` en el archivo tal como está en disco (confirmado con `grep`/`sed`
  directo, sin pasar por el asistente). Es decir, alguien saneó manualmente este archivo en
  particular antes de entregar este export — probablemente la propia DGACO/DGAS, antes de
  compartir el código. Esto importa porque **no todos los archivos recibieron ese saneo**: ver
  `php/apigetuser.php` en `11-autenticacion-y-alta.md`, que sí contiene una contraseña de BD y una
  clave de API reales, no redactadas. Nosotros seguimos sin reproducir ningún secreto real en
  esta documentación, redactado en origen o no. **Ver hallazgo de seguridad en
  `18-seguridad-y-notas.md`.**
- **Sesiones PHP nativas** (`session_*`) para autenticación — login por número de cuenta +
  contraseña vía POST a `php/metodos/login.php`.
- **Frontend**: jQuery + Bootstrap (bundle.js) + jQuery Validation + DataTables + Chart.js +
  Plotly + pdf.js + FontAwesome, cargados como `<script src>` sueltos en `php/head.php` (sin
  bundler/build step — varios se sirven desde CDNs externos: jsdelivr, cdnjs, datatables.net).
  Cache-busting de `css/main.css`/`master.css`/`slider.css` vía `?v=<?= md5(date('Y-m-d H:i:s')) ?>`
  — un hash que cambia cada segundo, es decir en la práctica **nunca cachea** (ineficiencia, no
  bug funcional).
- Sin `.env`/gestor de configuración visible — configuración (rutas, credenciales) hardcodeada
  directamente en los `.php`.

## Mapa de directorios (bajo `ema_dgaco/html/`)

| Ruta | Qué es | Tamaño aprox. |
|---|---|---|
| Archivos sueltos en raíz (`index.php`, `panel.php`, `atencion.php`, `plato.php`, ...) | Páginas/entry-points, ~30 archivos | 10,684 líneas |
| `cuestionarios/` | Motor genérico de cuestionarios + los 3 módulos reales | 10 archivos |
| `demo/` | Réplica de `cuestionarios/` para modo demo/sandbox público | 8 archivos |
| `php/preguntas/` | Librería de 17 tipos de pregunta reutilizables (dicotómica, likert, checkbox, snellen, etc.) | 17 archivos |
| `php/metodos/` (+ `php/metodos/panel/`) | Handlers de backend: login, alta, recálculo, overrides, panel admin | 21 archivos |
| `php/correos/`, `php/phpmailer/` | Envío de correo (PHPMailer de terceros) | 129 archivos |
| `php/*.php` sueltos | Partials de layout (`head`/`foot`/`navbar`/`sidebar`/`menu`) + integración DGAE | 12 archivos |
| `usuario/` | Área personal del estudiante: resultados, IMC, riesgos, materiales, bibliografía | 15 archivos |
| `alimentos/` + `api/generateMenu.php` etc. | Catálogo de alimentos + generador de menú/ejercicio/sueño | 51 + 6 archivos |
| `graficas/` + `graficas.php`/`graficas_mental.php` | Generación de gráficas (barras/boxplot) | 6+2 archivos |
| `cubos/` | Explorador OLAP/tabla dinámica genérico para administradores | 7 archivos |
| `materiales/` | PDFs/videos de material psicoeducativo (contenido estático, no código) | 15 archivos |
| `logs/` | Logs de aplicación (pequeño, 224K) | 55 archivos |
| `vendor/` | Librerías de terceros (jQuery, Bootstrap, PHPMailer, Chart.js, DataTables, FontAwesome) | 1818 archivos — no se documenta en profundidad |
| `img/`, `css/`, `js/` (raíz) | Assets globales | — |

Total código propio (excluyendo `vendor/`): **187 archivos PHP, ~38,700 líneas**, más ~15 JS y
~24 CSS.

## Plan de documentación (por secciones, para no cargar todo el código a la vez)

Cada archivo de esta lista se escribe y verifica por separado. Estado al momento de escribir este
índice:

| # | Archivo | Contenido | Estado |
|---|---|---|---|
| 00 | `00-indice-y-arquitectura-general.md` | Este documento | Hecho |
| 01 | `01-motor-cuestionarios.md` | `cuestionarios/cuestionario.php`, `guardar.php`, `condiciones.js`, `php/preguntas/*.php` — el motor genérico que renderiza y puntúa cualquier cuestionario | Hecho |
| 02 | `02-cuestionario-salud-fisica.md` | Módulo `salud_fisica_ema` + cruce contra `documentacion_salud_fisica.php` y la wiki ya auditada de `app-dgas.wiki` | Hecho |
| 03 | `03-cuestionario-salud-mental.md` | Módulo `salud_mental_ema` + cruce contra `documentacion_salud_mental.php` y la wiki ya corregida en `app-dgas.wiki` | Hecho |
| 04 | `04-cuestionario-salud-alimentaria.md` | Módulo `salud_alimentaria_ema` — sin documentación previa en ningún wiki | Hecho |
| 05 | `05-diccionario-cuestionarios.md` | `diccionario_cuestionarios.php` — generador de diccionario de datos | Hecho |
| 06 | `06-modulo-demo.md` | `demo/` — variante sandbox (incluye módulo "psicologia" no presente en producción) | Hecho |
| 07 | `07-area-usuario.md` | `usuario.php` + `usuario/*.php` — dashboard de resultados del estudiante | Hecho |
| 08 | `08-plato-nutricion.md` | `plato*.php`, `alimentos/`, `api/generate*.php` — generador de menú/ejercicio/sueño | Hecho |
| 09 | `09-panel-administrativo.md` | `panel.php`, `php/metodos/panel*`, `admin_overrides.php`, `busqueda.php`, `impersonar.php` | Hecho |
| 10 | `10-atencion-clinica.md` | `atencion.php` (2,326 líneas — el archivo más grande) + `atencion_api.php` — seguimiento clínico de casos | Hecho |
| 11 | `11-autenticacion-y-alta.md` | `registro.php`, `alta.php`, `recupera.php`, `login.php`, `password.php`, `dgae*.php` (validación institucional) | Hecho |
| 12 | `12-recalculo-y-scoring.md` | `recalcular_salud_mental.php` (todas sus variantes) — algoritmos de puntaje/riesgo | Hecho |
| 13 | `13-graficas-y-reportes.md` | `graficas*.php` — gráficas de barras/boxplot | Hecho |
| 14 | `14-cubos-olap.md` | `cubos/` — explorador de datos tipo tabla dinámica | Hecho |
| 15 | `15-integracion-app-dgas.md` | `sync_ema_to_dgas.php` — puente hacia el backend Laravel `app-dgas` | Hecho |
| 16 | `16-paginas-varias.md` | Páginas sueltas menores (`comprobante`, `gracias`, `sandbox*`, `ajustes`, `eliminar`, etc.) | Hecho |
| 17 | `17-layout-y-assets.md` | Partials de layout + inventario de `vendor/` + assets | Hecho |
| 18 | `18-seguridad-y-notas.md` | Consolidado transversal de hallazgos de seguridad/calidad de todas las secciones — **empezar por aquí si el objetivo es priorizar arreglos** | Hecho |

## Verificación de cobertura (2026-08-20, segunda pasada)

Después de la primera pasada se corrió un barrido automático (`grep` de cada nombre de archivo
`.php`/`.js` del proyecto contra las 17 secciones) para confirmar que nada se hubiera omitido por
ahorrar tokens. Resultado: **de los 187 archivos PHP propios (excluyendo `vendor/`), 186 ya
estaban mencionados** en algún documento — el único real fue `php/apigetuser.php`, que resultó ser
el hallazgo de seguridad más grave de toda la auditoría (ver `11-autenticacion-y-alta.md`,
apéndice, y `18-seguridad-y-notas.md` #5). También se profundizaron dos archivos que estaban
mencionados pero marcados explícitamente como "no leído, fuera de alcance" en la primera pasada:
`php/metodos/actualizar_datos_personales.php` (`07-area-usuario.md`) y `php/correos/correo.php`
(`17-layout-y-assets.md`).

Dónde sí se decidió deliberadamente **no** documentar a nivel de código, por ser librerías de
terceros y no código propio de esta app: `vendor/` (1,818 archivos: jQuery, Bootstrap, DataTables,
Chart.js, FontAwesome, jquery-easing) y `php/phpmailer/` (128 archivos). Se documentó su
presencia/versión/propósito en `17-layout-y-assets.md`, no su código interno. Si se quiere
auditar también el código de terceros (por ejemplo por la vulnerabilidad ya señalada de PHPMailer
5.2.14), avisar explícitamente — es un volumen de trabajo distinto (~10x el código propio) y no
se asumió por defecto.

También quedaron fuera por diseño (no por ahorro de tokens, es información operativa/contenido,
no código de aplicación): `logs/` (logs reales de producción, riesgo de PII) y el contenido binario
de `materiales/`/`img/`/`alimentos/img/` (solo se inventariaron nombres/cantidades).

**Relación con los otros repos de este proyecto**: `sync_ema_to_dgas.php` (sección 15) es
probablemente el punto de contacto real con `app-dgas` (Laravel). Los archivos
`documentacion_salud_fisica.php`/`documentacion_salud_mental.php` (secciones 02/03) son
documentación *interna de EMA* sobre sus propios cuestionarios — se usan como fuente adicional de
verdad, cruzada contra la wiki de `app-dgas.wiki` ya auditada en sesiones anteriores de este
proyecto (ver memoria: auditoría EMA wiki 2026-08-19).
