# Consolidado de seguridad y calidad — EMA

Este documento junta todos los hallazgos de seguridad/calidad reportados en las 17 secciones de
código (`01` a `17`), organizados por severidad. Cada punto cita entre paréntesis la sección donde
se documentó con más detalle (archivo/línea/evidencia de código) — este consolidado es el mapa
para priorizar, no el lugar para los detalles técnicos completos.

**Alcance de esta auditoría**: lectura de código fuente únicamente, contra el export entregado el
2026-08-20. No se hizo ningún intento de explotación real contra `app.ema.unam.mx` ni contra
ninguna base de datos — todo lo listado aquí es "esto es lo que el código permitiría", no "esto se
comprobó en producción". Se recomienda verificar cada punto crítico antes de actuar, pero varios
(especialmente los 4 primeros) son severos incluso en la lectura más conservadora del código.

## Cómo priorizar

Los 4 hallazgos "Crítico" de abajo son explotables **hoy, sin credenciales, contra datos reales de
estudiantes** (incluida información de riesgo suicida). Si solo se atiende un subconjunto de este
documento en el corto plazo, que sea ese. El resto de "Crítico"/"Alto" requiere al menos una cuenta
válida o acceso al código fuente, pero sigue siendo grave.

## Crítico

1. **Cadena completa de account takeover** (`11-autenticacion-y-alta.md`): contraseñas en MD5 sin
   sal + token de activación/recuperación derivado de un secreto estático hardcodeado en el código
   (`hash('sha256', $cuenta . 'CLAVE_SECRETA_DEMO')`, calculable para cualquier número de cuenta) +
   volver a "registrarse" desactiva la cuenta existente + el token no expira + la validación de
   "token inválido" está comentada en el código. Combinado, cualquiera con el código fuente puede
   tomar el control de cualquier cuenta sin tocar el correo de la víctima.

2. **Exportación masiva de datos de salud sin autenticación** (`14-cubos-olap.md`): el endpoint
   `query` de la API pública de `cubos/` permite descargar, sin login, hasta 10,000 filas por
   llamada (sin límite de llamadas visible) de las respuestas individuales completas de los
   cuestionarios de salud física y mental de todos los usuarios — incluye ítems de violencia,
   riesgo suicida y consumo de sustancias. El campo de anonimización existe en el código pero está
   configurado vacío. `get_columns.php`, en el mismo módulo, expone además el esquema completo de
   la tabla de usuarios (CURP, token, domicilio) también sin control de acceso.

3. **El servidor no valida el puntaje/nivel de riesgo clínico al guardar** (`01-motor-cuestionarios.md`,
   `12-recalculo-y-scoring.md`): `cuestionarios/guardar.php` inserta `puntuacion`/`puntuacion_retro`/
   `id_retroalimentacion` (incluida la categoría de riesgo suicida `EMA_especial`) directo desde
   `$_POST`, sin recomputar, y **sin verificar que el `id` del registro corresponda a la sesión
   activa**. Cualquiera que edite la petición HTTP puede falsificar su propio nivel de riesgo
   (incluido ocultar riesgo suicida real) o sobrescribir el resultado guardado de cualquier otra
   cuenta. El único recálculo server-side real es un script manual sin trigger automático (ni cron,
   ni hook, ni botón de panel) que su propio comentario admite que "hay que proteger después si se
   expone por navegador".

4. **`php/dgae.php` sin control de acceso, expone PII real** (`11-autenticacion-y-alta.md`): script
   de depuración que consulta el webservice institucional DGAE con una cuenta real hardcodeada y
   **imprime en pantalla** nombre, CURP, correos, teléfonos y domicilio. Si es alcanzable por HTTP
   sin sesión (no se encontró ningún guard en el archivo), es fuga directa de datos personales.

5. **`php/apigetuser.php` — secreto y credencial de BD reales, sin sanear, en un archivo que nadie
   referencia** (`11-autenticacion-y-alta.md`, apéndice — encontrado en una revisión de cobertura
   posterior el 2026-08-20). A diferencia de todo lo demás en este export (donde la contraseña de
   MySQL aparece como placeholder saneado, `[CONTRASENA_DE_ROOT]`), este archivo tiene una
   contraseña de BD real y una clave de API real en texto plano — ninguna se reproduce en esta
   documentación. Con esa clave, cualquiera resuelve nombre + ambos correos de cualquier número de
   cuenta de 9 dígitos vía una API pública con CORS abierto (`Access-Control-Allow-Origin: *`), sin
   límite de tasa. No se encontró ningún archivo en `ema_dgaco`, `app-dgas` ni `app-dgas-front` que
   llame a este endpoint — o lo consume un sistema externo no documentado en ningún repo, o es
   código huérfano con un secreto real filtrado. **Rotar ambos secretos de inmediato.**

## Alto

- **`panel.php` AJAX backend sin revalidar sesión** (`09-panel-administrativo.md`): la página
  contenedora sí valida privilegios, pero `php/metodos/panel.php` (quien sirve los datos reales por
  AJAX, incluidos **conteos de riesgo de suicidio por plantel**) no vuelve a comprobar `$_SESSION`
  — solo la lee para detalles cosméticos. Mismo patrón ("auth en la envoltura, no en el endpoint")
  confirmado también en el motor de cuestionarios y en autenticación — es un patrón recurrente de
  la app, no un caso aislado.
- **PHPMailer 5.2.14** (`17-layout-y-assets.md`) — versión de 2016 con RCE conocida y públicamente
  documentada (CVE-2016-10033/10045), afecta a todo lo anterior a 5.2.20.
- **Clave del webservice DGAE hardcodeada en texto plano**, repetida en 3 archivos
  (`11-autenticacion-y-alta.md`) — permite falsificar solicitudes al servicio institucional en
  nombre de EMA.
- **Credencial root de MySQL hardcodeada**, repetida en al menos 4 archivos distintos con conexión
  propia en vez de reusar `php/metodos/conect.php` (`00`, `12`, `15`) — usada además contra 2 bases
  de datos distintas desde `sync_ema_to_dgas.php`, ampliando el radio de impacto si se filtra.
- **`guardar.php`/`guardar_demo.php` sin whitelist real de tabla destino** (`01`, `06`):
  `$_POST['cuestionario']` solo se sanea a alfanumérico. La variante demo es explotable **sin
  cuenta**, contra la base de datos real de producción.
- **`demo/psicologia/` huérfano y alcanzable sin autenticación** (`06-modulo-demo.md`) — 135
  preguntas de un módulo que ningún link del sitio referencia, superficie de reconocimiento
  innecesaria.
- **IDOR en `plato.php`/`guardar_plato.php`** (`08-plato-nutricion.md`) — el `id` de usuario no se
  valida contra sesión, cualquiera lee/escribe el plato de otra cuenta.
- **`debug_plato.php` sin control de acceso**, opera contra la BD real de producción y expone
  `server_info`/errores detallados (`08`) — mismo patrón que `php/dgae.php`.
- **Sandbox escribe filas reales en tablas de producción** (`16-paginas-varias.md`): `sandbox.php`
  carga el generador real del cuestionario y su submit llega de verdad a `guardar.php`, protegido
  solo por una clave estática hardcodeada y visible en el código.
- **`precalcular.php`/`precalcular_entidad.php` disparables por HTTP sin autenticación**
  (`09-panel-administrativo.md`) — permiten forzar un recálculo completo de base de datos a
  demanda.
- **Endpoints `api/generate*.php` (menú/ejercicio/sueño con IA local) sin autenticación**
  (`08-plato-nutricion.md`) — abuso potencial de cómputo sin límite de tasa.
- **Token de la API de `cubos/` es el mismo token de activación de cuenta** ya señalado como
  derivable en el punto crítico 1 (`14-cubos-olap.md`) — comprometer ese token da acceso además a
  los datos personales y resultados completos de la víctima vía esta API.
- **Sin protección contra fuerza bruta en login** y **sesión de 25 días de duración**
  (`11-autenticacion-y-alta.md`).

## Medio

- **Cuentas reales hardcodeadas en la lógica de producción, en al menos 3 lugares distintos**: el
  número `306070211` aparece dos veces con propósitos no relacionados (etiqueta especial en
  `usuario.php`, `07-area-usuario.md`; privilegio de borrado masivo en `generar_imagen.php`, `08`),
  el número `306070212` altera el flujo de redirección post-login (`11`), y `426151182` es la
  cuenta de prueba impresa por `php/dgae.php` (crítico 4). Ninguno debería vivir en código — son
  residuos de pruebas que deberían ser datos en tabla.
- **`busqueda.php` muestra tarjetas clínicas ("Alergias/Salud Mental/...") con texto hardcodeado
  idéntico para cualquier cuenta buscada** (`09-panel-administrativo.md`) — riesgo de confusión
  clínica (no de fuga de datos de terceros, pero sí de decisión clínica basada en dato falso).
- **IDOR en lectura/descarga de archivos clínicos**: cualquier atendedor autenticado puede
  leer/descargar el material de cualquier caso sin verificar asignación, sin bitácora de lectura
  (`10-atencion-clinica.md`). Mismo módulo: sin límite de tamaño/tipo en subida de archivos.
  Probable bug funcional adicional: el botón de descarga de archivos parece roto (lee la acción de
  `$_POST` en una navegación GET).
- **`impersonar.php`/`dejar_impersonar.php` sin auditoría** de quién impersonó a quién y cuándo
  (`09`) — los controles de acceso básicos sí están bien.
- **Dos motores de riesgo distintos y no sincronizados**: el heurístico de `probas.php` (fallback,
  nunca persistido pese a un comentario que dice que sí) puede mostrar un número distinto al que
  luego calcule el motor oficial para el mismo usuario (`07`, `12`).
- **Salida sin escapar en varios puntos**: `alta.php` imprime `$nombres` de DGAE sin
  `htmlspecialchars` (`11`); `riesgos_salud.php`/`riesgos_salud_mental.php` interpolan datos de BD
  crudos dentro de un bloque `<script>` sin `json_encode` (`07`); el texto de pregunta se interpola
  sin escapar en los 6 scripts de `graficas/`, aunque ahí el vector requiere ya tener acceso admin
  a la definición de cuestionarios (`13`). Ninguno tiene explotación confirmada hoy, todos son
  patrones fragiles ante un cambio futuro de qué contenido puede llegar a esas columnas.
- **`diccionario_cuestionarios.php` lee `$_SESSION['privilegios']` pero nunca lo aplica**
  (`05-diccionario-cuestionarios.md`) — control de acceso con intención de existir, inconcluso.
- **Contraseña en `localStorage` del navegador en texto plano** cuando se marca "recordar
  contraseña", tanto en login (`index.php`) como justo después de crear la contraseña en
  `alta.php` (`00`, `11`).
- **`sync_ema_to_dgas.php`: `DROP TABLE` + recreación completa cada noche sin transacción que
  envuelva el proceso** (`15-integracion-app-dgas.md`) — una corrida interrumpida deja la tabla
  destino a medias, sin rollback. Además, **no hay confirmación de que `app-dgas` (Laravel)
  realmente consuma la base `ema_dgas`** que este script llena — el `.env` local del repo Laravel
  apunta a otra base (`apidb`); confirmar con el equipo de infraestructura si esto sincroniza datos
  que nadie usa, o si hay una dependencia oculta no documentada en el código versionado.
- **`ajustes.php` ejecuta su query antes de validar sesión** (impacto bajo en la práctica) y
  redirige a `ingreso.php`, un archivo que no existe en este export (`16`).
- **`php/dgae_vigencia.php` arma su UPDATE por concatenación de strings** en vez de prepared
  statements, inconsistente con el resto del módulo de autenticación (`11`).

## Bajo / calidad (no son incidentes, pero vale la pena registrarlos)

- `sql_mode` sin modo estricto desactivado globalmente en la conexión (`00`) — inserts con
  truncamiento/tipos implícitos silenciosos.
- Cache-busting basado en `md5(date(...))` que cambia cada segundo — en la práctica los CSS nunca
  cachean (`00`, `17`).
- Documentación interna "protegida" por una contraseña trivial: tanto
  `documentacion_salud_fisica.php` como `documentacion_salud_mental.php` comparan `$_GET['key']`
  contra un hash cuyo propio comentario en el archivo revela en texto plano que la contraseña es la
  palabra `ema` (`02`, `03`).
- **La documentación interna oficial de salud mental tiene errores reales frente al código**,
  incluyendo la polaridad invertida del cutoff de apoyo social (`03`, confirmado con el código de
  scoring real en `12`) — relevante porque es plausible que esa misma documentación haya sido la
  fuente original de al menos parte de la desincronización que se encontró y corrigió en la wiki de
  `app-dgas.wiki` en una sesión anterior de este proyecto.
- Código muerto: `php/sidebar.php` (0 referencias), 4 archivos de `php/preguntas/` no conectados al
  dispatcher actual, `activacion_modulos.php` referenciado pero ausente, bloque de redirección
  encadenada salud_fisica→salud_mental→salud_alimentaria→plato aparentemente roto (`01`, `17`).
  `php/preguntas/duracion.php` no renderiza ningún control (roto si algún módulo real lo usa).
- Restos de naming de productos anteriores no relacionados con la marca actual: "ssacu" en
  `navbar_piloto.php`, "misalud" en `sidebar.php` (`17`).
- `php/menu.php`/`php/menu_admin.php` ~90% duplicados — mismo patrón de duplicación que ya se
  resolvió una vez en el repo hermano `app-dgas-front` en una sesión anterior de este proyecto
  (`17`).
- `js/slider.js` es la librería de terceros bootstrap-slider v10.2.0, mal ubicada fuera de
  `vendor/` (`17`). Librerías cargadas desde CDN externo sin atributo `integrity`/SRI (`14`, `17`).
- Bugs cosméticos de copy-paste: `$titulo` dice `"salud_mental_ema"` en el módulo físico (`02`);
  comentario de cabecera de salud mental copiado en `salud_alimentaria_ema_condiciones.js` (`04`).
- Sección de vapeadores (p61-67 de salud mental) recolecta datos pero nunca genera retroalimentación
  de riesgo — el propio comentario del código reconoce que quedó sin terminar (`03`).
- PCL-5 nunca compara su suma contra un umbral estándar del instrumento — la gravedad sale solo de
  duración e interferencia (`12`) — confirmar con el equipo clínico si es una decisión deliberada.
- `comprobante.php` construye una URL de verificación con el dominio mal formado y que nunca se usa
  en el HTML final (`16`); `eliminar.php` tiene un texto de UI que no coincide con lo que realmente
  valida (`16`).
- `info.php` accidentalmente no expone `phpinfo()` por un error de sintaxis — dejarlo documentado
  para que nadie lo "arregle" sin agregar control de acceso, o mejor, para eliminarlo (`16`).
- Contenido desactualizado servido públicamente en el demo alimentario (25 preguntas vs. 22 reales)
  y duplicación completa del motor sin mecanismo de sincronización entre `demo/` y el real (`06`).

## Patrones transversales (para leer junto con el resto de esta lista)

1. **"Auth en la envoltura, no en el endpoint"** aparece de forma independiente en al menos 4
   secciones distintas (motor de cuestionarios, autenticación, panel administrativo, diccionario de
   cuestionarios) — sugiere que es una convención de arquitectura de la app, no errores aislados.
   Vale la pena una revisión transversal de todos los `php/metodos/*.php` bajo ese criterio
   específico, no solo los que esta auditoría ya cubrió.
2. **Prepared statements son inconsistentes entre módulos**: `admin_overrides.php`, `atencion.php`,
   `graficas/*`, `guardar_plato.php` y los 4 endpoints autenticados de `cubos/` los usan
   correctamente; buena parte del resto de la app no. No es un problema de una sola persona/módulo
   — es una práctica que existe en el equipo pero no se aplica de forma uniforme.
3. **Herramientas de depuración/sandbox dejadas alcanzables en producción** sin (o con poco) control
   de acceso es un patrón que se repite en `php/dgae.php`, `debug_plato.php`, `sandbox.php`,
   `get_columns.php`/`docs.php` de `cubos/`, y parcialmente `precalcular*.php`.
