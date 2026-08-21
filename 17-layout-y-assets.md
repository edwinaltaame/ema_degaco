# 17 — Layout y assets

Partials de layout reutilizados entre páginas, hojas de estilo/JS globales, e inventario de
`vendor/` y `materiales/`. Sección de inventario — sin profundidad clínica/de negocio.

## Partials de layout (`php/*.php`)

| Archivo | Qué renderiza | Depende de sesión | Usado por |
|---|---|---|---|
| `php/head.php` | `<head>` completo: metadatos, CDNs (jQuery, Bootstrap, jQuery Validation, DataTables, Chart.js vía `vendor/`, pdf.js/Plotly/DataTables vía CDN externo), CSS globales con cache-bust `md5(date())` | No | Todas las páginas que arman su propio `<head>` |
| `php/foot.php` | Cierre de `<body>`: modal de "¿Seguro que quieres salir?", modal de Aviso de Privacidad (texto legal completo embebido, versión 2.0 del 10 jun 2025), modal de Preguntas Frecuentes (13 FAQs embebidas sobre número de cuenta, SIAE/DGAE, recuperación de contraseña, guardado de progreso ~24h), `<script src="js/main.js">` | No | Páginas que incluyen `head.php` |
| `php/navbar.php` | Navbar superior fija con logo UNAM+EMA y dropdown de usuario (Inicio/Aviso de privacidad/Comprobante/Eliminar cuenta/Salir). Clic 5 veces en el logo en <1s redirige a `space.php` (easter egg / acceso oculto — ver `16-paginas-varias.md` para qué es `space.php`) | Lee `$nombre` (debe estar seteada antes del include) | `eliminar.php`, `comprobante.php`, `aviso_de_privacidad.php`, `usuario.php` |
| `php/navbar_piloto.php` | Versión reducida de `navbar.php`: mismo logo + mismo easter egg de 5 clics, pero **sin** dropdown de usuario ni links. `static-top` en vez de `fixed-top`. El alt-text de la imagen dice "Logo ssacu" (nombre de un producto/proyecto anterior, resto de la app no usa ese nombre en ningún otro lado revisado) | No | Solo `demo.php` |
| `php/sidebar.php` | Sidebar lateral estilo plantilla "SB Admin 2" (`sidebar-brand`, `sidebar-heading`, `sidebarToggle`), clases con prefijo `misalud` (otro nombre de producto anterior) | — | **Ninguna página lo incluye** — archivo huérfano, ver Hallazgos |
| `php/menu.php` | Navbar superior del **panel de personal de salud** (Panel / Búsqueda / Gráficas salud física / Gráficas salud mental / Salir), resalta la pestaña activa comparando `basename($_SERVER['SCRIPT_FILENAME'])`. Lee `$_SESSION['privilegios']`, `$_SESSION['tipo']`, `$_SESSION['plantel_asignado']`; si `privilegios == 4` (admin de entidad/plantel) muestra un badge con el nombre del plantel asignado | Sí — requiere sesión con `privilegios`/`id` seteados | `panel.php`, `busqueda.php`, `graficas.php`, `graficas_mental.php` |
| `php/menu_admin.php` | Navbar mínima solo con "Overrides" y "Salir" — ~90% HTML/CSS duplicado de `php/menu.php` con un único link distinto | Lee `$_SESSION['privilegios']`/`id` pero no los usa para gatear nada visible | Solo `admin_overrides.php` |

Nota: existe un `usuario/menu.php` **distinto** (submenú del área personal del estudiante, no
del panel de personal de salud) — mismo nombre de archivo, propósito y ubicación distintos. Se
documenta en `07-area-usuario.md`, no aquí.

## CSS globales (`css/`)

| Archivo | Líneas | Contenido |
|---|---:|---|
| `css/main.css` | 12,739 | El grueso real del sistema de diseño — a juzgar por el tamaño y las clases (`sidebar`, `topbar`, `scroll-to-top`, `btn-accion`) es una plantilla admin tipo "SB Admin 2" completa, no CSS propio de EMA. No se transcribe. |
| `css/master.css` | 278 | Overrides/adiciones puntuales sobre `main.css`. |
| `css/slider.css` | 329 | Estilos del widget de slider (bootstrap-slider, ver abajo). |

Solapamiento de selectores de primer nivel entre `main.css` y `master.css`: solo 3
(`.btn-accion`, `.btn-unam`, `.error`) — duplicación menor, no comparable a la que se encontró y
corrigió en el plugin WordPress hermano (`app-dgas-front`, ver memoria del proyecto); no amerita
una unificación urgente.

## JS globales (`js/`)

| Archivo | Líneas | Contenido |
|---|---:|---|
| `js/main.js` | 23 | Trivial: comportamiento del botón "scroll to top" (mostrar/ocultar en scroll + scroll suave con jQuery Easing). |
| `js/slider.js` | 2,188 | **Es la librería de terceros `bootstrap-slider` v10.2.0** (comentario de versión en la cabecera), no código propio de EMA. Está ubicada en `js/` en vez de `vendor/` — inconsistencia de organización menor. Es el motor detrás del widget de rango 0-10 (`.slider(...)`) que ya se había identificado al analizar `seccionesfisicaema.html`/`seccionesmentalema.html` en sesiones anteriores de este proyecto (pregunta "Califica tu nivel de salud"). |

## Inventario de `vendor/` (terceros)

| Paquete | Versión detectada | Notas |
|---|---|---|
| jQuery | 3.6.0 | `vendor/jquery/` — build completo + slim, min y sourcemaps |
| Bootstrap | 4.6.0 (bundle incluye Popper) | `vendor/bootstrap/js/bootstrap.bundle.min.js` |
| jQuery Easing | sin versión explícita en cabecera | usado por scroll-to-top |
| Chart.js | 2.9.4 | `vendor/chart.js/` (bundle + min + no-bundle) |
| DataTables | Bootstrap4 integration, sin número de versión en archivo (nombre de paquete `dataTables.bootstrap4`) | usado en tablas admin (panel, cubos, etc. — se documentará en sus secciones respectivas) |
| FontAwesome Free | paquete `@fortawesome/fontawesome-free`, ver `package.json` interno | íconos en toda la app |
| **PHPMailer** | **5.2.14** | `php/phpmailer/` — **versión desactualizada de 2016**. Las versiones de PHPMailer anteriores a 5.2.20 tienen una vulnerabilidad de ejecución remota de código conocida y públicamente documentada (CVE-2016-10033 / CVE-2016-10045) al construir el remitente desde entrada no confiable. **Hallazgo de seguridad — ver `18-seguridad-y-notas.md`.** |

### `php/correos/correo.php` (163 líneas — leído en una revisión de cobertura posterior)

No es lógica de envío — solo define dos plantillas de correo HTML como heredocs de PHP:
`$mensaje_inscripcion` (activación de cuenta nueva) y `$mensaje_recupera` (recuperación de
contraseña), consumidas presumiblemente por `php/metodos/alta.php`/`password.php` al llamar a
PHPMailer. Ambas plantillas interpolan `{$nombre_destino}`, `{$enlace}`, `{$correo_destino}` y
`{$fecha}` directo dentro del HTML **sin `htmlspecialchars()`** — si `nombre_destino` viniera de
un dato editable por el usuario con marcado HTML, se renderizaría tal cual en el correo (HTML
injection de baja severidad práctica en un cliente de correo, pero inconsistente con buenas
prácticas). Dato curioso de proveniencia: el `<title>` de ambas plantillas dice **"Mi Salud
También es Mental - Activación"** — el nombre de un programa distinto de DGACO, no "EMA" — mismo
patrón de contenido copiado de otro programa institucional que ya se había detectado en el modal
de Aviso de Privacidad (sección 11).

No se auditó el código interno de estas librerías — solo se confirma su presencia/versión.

## Inventario de `img/`

19 archivos: 13 `.png`, 3 `.svg` (más algunos sin extensión estándar no contados aquí). Logos
institucionales (UNAM, EMA en variantes blanco/color), íconos temáticos de la landing
(`fortaleza.png`, `presencia.png`, `conscientia.png`, `beber_menos.png`, `meditacion.svg`,
`mono.svg`). Contenido puramente visual, no requiere documentación adicional.

## Inventario de `materiales/` (contenido psicoeducativo estático)

15 archivos, ~285 MB en total (dominado por los `.mp4`). Sin código — son los recursos que
`usuario/materiales.php` expone al estudiante (ver `07-area-usuario.md`):

**PDFs** (folletos informativos, ~1-5 MB c/u): `actividad_fisica.pdf`, `diabetes.pdf`,
`hipertension.pdf`, `mhgap.pdf`, `obesidad.pdf`, `primeros_auxilios.pdf`.

**Videos** (`.mp4`, 4-90 MB c/u — los de relajación/respiración son los más pesados):
`autocuidado.mp4`, `autogena.mp4` (52.9 MB), `higiene_sueno.mp4`, `imagineria.mp4` (90.4 MB, el
más grande), `mindfulness.mp4`, `muscular_progresiva.mp4`, `relajacion.mp4`,
`respiracion_diafragmatica.mp4` (51.2 MB), `respiracion.mp4`.

Todos fechados may/jul 2025 — contenido relativamente reciente respecto al resto del código.

## Hallazgos de calidad

1. **`php/sidebar.php` es código muerto** — 57 líneas, cero referencias (`require`/`include`) en
   todo el proyecto. Candidato a eliminar; su naming (`misalud`) sugiere que es un remanente de un
   rebranding o de un producto anterior.
2. **Restos de naming de productos previos**: `navbar_piloto.php` usa alt-text "Logo ssacu" y
   `php/sidebar.php` usa clases `bg-gradient-misalud` — ninguno de estos nombres ("ssacu",
   "misalud") aparece en la marca actual (EMA/DGAS/DGACO). Vale la pena preguntar al equipo si son
   remanentes inofensivos o pistas de una migración incompleta.
3. **`php/menu.php` y `php/menu_admin.php` están ~90% duplicados** (mismo HTML de header/logo,
   mismo CSS responsive) por una sola fila de links distinta — candidato a unificar en un solo
   partial parametrizado, de forma análoga a como se centralizaron los CSS repetidos entre vistas
   en `app-dgas-front` en una sesión anterior de este proyecto.
4. **PHPMailer 5.2.14 con RCE conocida (CVE-2016-10033/10045)** — el hallazgo más concreto y
   accionable de esta sección; ver detalle arriba y consolidado en `18-seguridad-y-notas.md`.
5. **`js/slider.js` es una librería de terceros mal ubicada** en `js/` (debería vivir en
   `vendor/bootstrap-slider/` o similar) — cosmético, no funcional.
6. Duplicación de selectores CSS entre `main.css`/`master.css` es mínima (3 clases) — no requiere
   acción.
