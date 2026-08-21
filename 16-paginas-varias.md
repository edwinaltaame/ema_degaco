# Páginas varias de EMA

Cubre páginas sueltas menores no incluidas en otras secciones (auth: sección 11; demo: sección 06;
atención clínica: sección 10; panel/overrides/búsqueda: sección 09; plato: sección 08).

## Tabla resumen

| Archivo | Qué hace | Control de acceso | BD |
|---|---|---|---|
| `comprobante.php` | Genera un "comprobante de finalización EMA 2025" con folio (`substr(md5($_SESSION['cuenta']),0,10)` en mayúsculas), cuenta y fecha. Construye una `$verifyUrl` de verificación pero **nunca la usa** en el HTML (código muerto) y su dominio está mal formado: `https://app.ema.unam.mx.php/comprueba.php` (el `.php` quedó pegado al dominio, no es una ruta válida). | Requiere `$_SESSION['id']`, si no redirige a `index.php`. | Ninguna — solo lee sesión. |
| `gracias.php` | Página decorativa de agradecimiento con animación de fuegos artificiales en `<canvas>`. Sin ningún link/redirect de salida (callejón sin salida). | Ninguno — ni siquiera llama `session_start()`. Correcto para una página puramente decorativa. | Ninguna. |
| `space.php` | Ver detalle abajo — no es parte de la app clínica. | Ninguno. | Ninguna. |
| `location.php` | Ver detalle abajo. | Ninguno (no debe tenerlo). | Ninguna. |
| `index_prox.php` | Página estática "próximamente" (export literal de un widget Elementor de WordPress, con clases `.elementor-*`/`data-widget_type` pegadas tal cual). No tiene lógica PHP — es HTML puro con extensión `.php`. Sirve como landing de mantenimiento cuando el ingreso a EMA aún no está habilitado. | N/A | Ninguna. |
| `sandbox.php` / `sandbox_cuestionario.php` | Ver detalle abajo. | Clave estática por querystring — ver hallazgos. | **Sí escribe en las tablas reales de producción** — ver hallazgos. |
| `ajustes.php` | Página de "Ajustes" del usuario logueado — en la práctica solo muestra un toggle de notificaciones por SMS (sin persistir nada, no hay handler que lo guarde) y el nombre de usuario en un campo de solo lectura. Funcionalmente es un placeholder. | Verifica `isset($_SESSION['id'])`, pero la query a BD ya se ejecutó ANTES de esa verificación (ver hallazgos). Redirige a `ingreso.php` si falla — **ese archivo no existe en este export** (ver hallazgos). | `SELECT * FROM a_perfil WHERE id = '$id'`. |
| `eliminar.php` | Formulario de "Eliminar cuenta". El campo de confirmación dice "Escribe tu nombre completo" pero en realidad compara contra el **número de cuenta** (queda en el atributo `placeholder`, visible en el HTML fuente, no un nombre). El borrado real ocurre vía AJAX a `php/metodos/delete_account.php` (ya documentado en la sección 11 — no se repite aquí). | Requiere `$_SESSION['cuenta']`, si no redirige a `index.php`. | Ninguna directamente (delega a `delete_account.php`). |
| `test.php` | `echo "Hola mundo :3";` — archivo de prueba trivial, sin lógica. | Ninguno. | Ninguna. |
| `info.php` | Contiene `<?php phpinfo() <-- falta ; ?>` — la sintaxis es inválida (le falta el `;`, y el texto `<-- falta` quedó pegado como si fuera un comentario dejado por error, pero está DENTRO de las etiquetas `<?php ?>`, así que es código, no comentario). Esto causa un error de parseo PHP en cada request. Ver hallazgo de seguridad — es "seguro" por accidente. | N/A | Ninguna. |

## Detalle: `space.php` y `location.php`

Ninguno de los dos es lo que el nombre sugiere a primera vista, y ninguno tiene relación con el
propósito clínico de la app:

- **`location.php`**: es un redirector de "deep link" para la app móvil. Detecta el
  `User-Agent` y hace `header('Location: ...')` 302 hacia Google Play si es Android, hacia
  `https://app.ema.unam.mx` (universal link) si es iOS, o hacia la web normal como fallback. Es
  una utilidad legítima y bien acotada — probablemente el destino de un QR físico o un link corto
  compartido en campañas.
- **`space.php`**: es, literalmente, un mini-juego de "atrapa al topo" (whack-a-mole) llamado
  **"Pégale al Covicho"** (un "covicho" = referencia visual a un virus/COVID, emoji 🦠), con
  tablero 3×3, cronómetro de 30s y marcador de puntos. Es HTML+JS autocontenido, sin backend, sin
  sesión, sin relación alguna con cuestionarios ni datos de usuario. Aparenta ser un easter
  egg/actividad de distracción dejada en el código, no una feature documentada en ningún flujo
  visible del resto de la app (no se encontró ningún link hacia `space.php` en el resto de páginas
  revisadas en esta auditoría).

## Detalle: `sandbox.php` / `sandbox_cuestionario.php`

Herramienta de depuración interna para desarrolladores: `sandbox.php` arma un panel de dos
columnas (iframe con el cuestionario real en vista móvil + log de eventos en tiempo real) y
`sandbox_cuestionario.php` es lo que corre dentro del iframe, cargando el generador REAL del
cuestionario (`cuestionarios/{modulo}/{modulo}_cuestionario.php`) vía `$.load()`, exactamente como
lo hace `usuario.php` en producción, para poder inspeccionar en vivo saltos condicionales,
cálculos de puntuación y errores JS mientras alguien responde de prueba.

Ambos archivos limitan `$cuestionario` a la whitelist `['salud_fisica_ema', 'salud_mental_ema']`
(correcto, sin inyección de ruta ahí) y sí tienen una barrera de acceso — a diferencia de otras
herramientas de debug encontradas en esta app (`dgae.php`, `debug_plato.php`, ambas sin ningún
control). Pero la barrera es débil: una clave estática hardcodeada directamente en el código
fuente de ambos archivos, con un comentario que literalmente dice "cambiar en producción" — no se
reproduce aquí el valor exacto por la misma convención de esta auditoría de no repetir secretos,
pero está a la vista de cualquiera con acceso al repositorio, no rota, sin expiración ni registro
de quién la usó.

**Hallazgo más importante**: el sandbox NO es una simulación aislada. `sandbox_cuestionario.php`
genera un pseudo-id de prueba (`md5('sandbox_' . fecha_hora . rand(1,100000))`) y lo pasa como
`?id=` al generador real, que a su vez alimenta el formulario real que hace su POST real a
`cuestionarios/guardar.php` (el mismo endpoint ya documentado en la sección 01, con el bug de
tabla-destino sin whitelist real). El JS del sandbox solo intercepta el evento *después* de que el
AJAX ya tuvo éxito, para mostrar "✅ Datos guardados (AJAX OK)" en el log y bloquear el
`location.replace` de redirección — es decir, **el guardado contra la base de datos real de
producción sí ocurre**; lo único que el sandbox evita es que el navegador navegue fuera de la
página de depuración. Cada sesión de prueba en el sandbox dejará una fila real, con un id
inventado no ligado a ninguna cuenta, en las tablas `r_salud_fisica_ema`/`r_salud_mental_ema` de
producción.

## Hallazgos de seguridad/calidad

1. **Sandbox contamina datos reales de producción** (ver detalle arriba) — cada uso del sandbox
   inserta filas de prueba en las tablas reales de resultados, con un `id` aleatorio no asociado a
   ninguna cuenta real, protegido solo por una clave estática hardcodeada y visible en el código
   fuente.
2. `ajustes.php` ejecuta la query `SELECT * FROM a_perfil WHERE id = '$id'` **antes** de verificar
   `isset($_SESSION['id'])` — el query corre incluso en requests sin sesión válida (con `$id`
   forzado a `0` vía `intval()` de un valor nulo, así que el impacto práctico es bajo, pero es el
   mismo patrón de "verificar después de actuar" que ya se repite en otras secciones de esta
   auditoría). Además usa `session_set_cookie_params()` con un tiempo de vida absurdamente largo
   (del orden de 3.6×10^18 segundos — miles de millones de años), y redirige en caso de fallo a
   `ingreso.php`, un archivo que **no existe en este export** (el login real vive en `index.php`)
   — probable enlace roto/código heredado de una versión anterior del sitio.
3. `comprobante.php` construye una URL de verificación (`$verifyUrl`) con un dominio mal formado
   (`app.ema.unam.mx.php/...`, el `.php` pegado al hostname en vez de ser parte de la ruta) que
   además nunca se usa en el HTML final — funcionalidad de verificación de folio aparenta estar
   rota o inconclusa.
4. `eliminar.php`: el texto de UI ("escribe tu nombre completo") no coincide con lo que realmente
   se valida (el número de cuenta, visible en el propio HTML como `placeholder`) — no es un fallo
   de seguridad grave por sí mismo (la validación real de la baja ocurre server-side en
   `delete_account.php`, fuera de este archivo), pero es una discrepancia de UX/copy que puede
   confundir al usuario sobre qué está confirmando.
5. `info.php` intenta llamar `phpinfo()` pero el archivo tiene un error de sintaxis (`falta ;`)
   que lo hace fallar con error de parseo en cada request — **por accidente, esto es lo correcto**:
   si alguien "arregla" ese punto y coma sin agregar control de acceso, expondría `phpinfo()`
   (versión de PHP, módulos cargados, variables de entorno, rutas del servidor) sin autenticación
   — vale la pena documentarlo para que nadie lo "arregle" ingenuamente sin también protegerlo o,
   mejor, eliminarlo.
6. `test.php` e `index_prox.php` no representan riesgo — son contenido estático/trivial, pero
   `index_prox.php` es HTML exportado de Elementor/WordPress con metadatos (`data-widget_type`,
   clases `elementor-element-ba10134`) que revela que fue copiado de un sitio construido en otra
   plataforma, no generado por esta app — dato menor de proveniencia, no de seguridad.
