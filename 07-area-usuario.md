# Área de usuario — dashboard de resultados del estudiante

Cubre `usuario.php` (raíz) + los 14 archivos de `usuario/`. Esta es la pantalla que ve el
estudiante después de contestar (o mientras le falta contestar) los 3 cuestionarios: sus
resultados, recomendaciones y materiales de apoyo.

## `usuario.php` — orquestador

Requiere sesión activa (`$_SESSION['id']`); si no hay sesión, redirige a `index.php`. `$id`
(entero, de sesión) se fuerza con `intval()` antes de usarse en SQL; `$cuenta` (string) se pasa
por `mysqli_real_escape_string()` — ambas defensas explícitas contra inyección SQL, con
comentarios en el propio código que lo dejan claro (`// id es INT; forzar entero (anti-SQLi)`).
Todas las queries de esta página filtran por el `id`/`cuenta` de **sesión**, nunca por un
parámetro de URL — no hay superficie de IDOR aquí.

Cadena de datos que arma antes de incluir cualquier subpágina:
1. Perfil (`a_usuario`), consentimiento de contacto (`a_consentimiento` + terapeuta asignado vía
   segunda query a `a_usuario`).
2. Respuesta más reciente de `r_salud_fisica_ema`/`r_salud_mental_ema` (por `cuenta`).
3. `a_datos_personales` — tabla que la propia página **crea si no existe** (`CREATE TABLE IF NOT
   EXISTS`, con `@` para silenciar el error si ya existe) — permite al estudiante sobreescribir
   peso/estatura/edad/sexo/alergias/enfermedades/discapacidad con valores propios, editables desde
   `datos_personales.php`, con fallback a los valores del cuestionario de salud física
   (`p4`=peso, `p5`=estatura) si nunca los personalizó.
4. `a_modulos_ema` — qué cuestionario le falta responder; si falta alguno, en vez de mostrar el
   dashboard carga automáticamente ese cuestionario (`carga(...)` sobre el contenedor) antes de
   dejar ver resultados.

Nota curiosa: `$discapacidad = $cuenta == '306070211' ? 'Motriz' : '';` — un número de cuenta real
hardcodeado como caso especial en el código (ver hallazgo de seguridad/calidad al final).

La sección "IA" (menú/ejercicio/sueño generados por IA) existe completa en el HTML pero está
**comentada** — no se muestra a los usuarios; solo quedan activas "Resultados" y "Materiales".

## Tabla resumen de subpáginas

| Archivo | Qué muestra | De dónde lee | ¿Calcula o solo presenta? |
|---|---|---|---|
| `datos_personales.php` | Tarjeta editable: peso, estatura, IMC, edad, sexo, alergias, enfermedades, discapacidad | Variables ya armadas por `usuario.php` | Solo presenta; el guardado va por AJAX a `php/metodos/actualizar_datos_personales.php` (no revisado, fuera de este alcance) |
| `valida_probas.php` | (invisible, sin salida propia) | `$riesgos_f`/`$riesgos_m` (de `r_salud_*_ema.riesgos`) | Decide si hace falta calcular — ver detalle abajo |
| `probas.php` | (sin salida propia, solo define `calculaProbas()`) | `r_salud_fisica_ema`, `r_salud_mental_ema`, tabla `prevalencias_mx` | **Calcula** — algoritmo de riesgo alternativo, ver detalle abajo |
| `riesgos_salud.php` | Gráfica polar (Chart.js) de riesgo físico: Diabetes/Hipertensión/Cardiovascular/Cáncer + recomendaciones | `$texto_riesgos_fisica` (ya resuelto por `valida_probas.php`) | Solo presenta |
| `riesgos_salud_mental.php` | Gráfica radar de riesgo mental: Ansiedad/Depresión/Estrés/TDAH/Consumo de sustancias | `$texto_riesgos_mental` | Solo presenta |
| `imc.php` | Gráfica de barras IMC vs. media UNAM (25.7, hardcodeado) + recomendación por rango | Variables de sesión ya cargadas | Calcula el IMC en JS (una línea), trivial |
| `metabolismo.php` | Gráfica de barras de Metabolismo Basal (fórmula Harris-Benedict abreviada) vs. media UNAM (1685 kcal, hardcodeado) | Variables ya cargadas | Calcula en JS, trivial |
| `alimentacion.php` | Tarjeta de consejos de alimentación + tabla de metas de macros | Nada — **contenido 100% estático**, igual para todos los usuarios | No calcula ni personaliza (ver hallazgo) |
| `materiales.php` | Biblioteca de 9 videos de autocuidado/relajación/sueño (`materiales/*.mp4`) | Nada, lista hardcodeada | No calcula |
| `bibliografia.php` | Biblioteca de 5 PDFs institucionales OMS (hipertensión, diabetes, obesidad, actividad física, salud mental) | Nada, lista hardcodeada | No calcula |
| `unapdi.php` | Tarjeta de contacto de la Unidad para la Atención a Personas con Discapacidad (teléfono, correo, horario, ubicación) | Nada, contenido estático | No calcula |
| `atencion_psicologica.php` | Flujo de consentimiento de contacto + datos de contacto por WhatsApp + terapeuta asignado si existe | `$c_si`/`$terapeuta`/`$t`/`$t_si` (de `usuario.php`) | No calcula; dispara POST a `php/metodos/consentimiento.php` |
| `menu.php` | Generador de menú por IA (**sección deshabilitada**, no se muestra hoy) | `api/generateMenu.php` / `api/defaultMenu.json` | Cálculo delegado a la API (documentada en `08-plato-nutricion.md`) |
| `ejercicio.php` | Generador de rutina de ejercicio por IA (**deshabilitado**) | `api/generateWorkout.php` / `api/defaultWorkout.json` | Ídem, delegado |
| `sueno.php` | Generador de rutina de higiene de sueño por IA (**deshabilitado**) | `api/generateSleepRoutine.php` / `api/defaultSleep.json` | Ídem, delegado |

## Detalle: `probas.php` / `valida_probas.php` — el segundo motor de riesgo

`probas.php` NO son "pruebas" (resultados de laboratorio) ni evaluaciones — el nombre es
engañoso. Es la contracción de **"probabilidades"**: un estimador de riesgo que corre **solo como
fallback**, cuando la columna `riesgos` de `r_salud_fisica_ema` o `r_salud_mental_ema` todavía
está vacía (es decir, cuando el motor "oficial" de recálculo — documentado en
`12-recalculo-y-scoring.md` — aún no corrió para ese usuario). `valida_probas.php` es el
disparador: si cualquiera de las dos columnas viene vacía, incluye `probas.php` y llama a
`calculaProbas()`.

El algoritmo es un **heurístico multiplicativo tipo "prior × razones de verosimilitud"** (no un
Bayes real con normalización): parte de una prevalencia base por condición y rango de edad (tabla
`prevalencias_mx`), y la va multiplicando por factores de riesgo (>1) o protectores (<1) según
respuestas puntuales del cuestionario — sexo biológico, IMC, horas de sueño, ejercicio, amigos que
fuman/beben, antecedentes personales y familiares (diabetes/hipertensión/cáncer/depresión/etc.),
trauma (cualquier "sí" en p1-p15 salud mental excepto p2/p4/p6, que son las preguntas de "¿por
parte de quién?"), PCL-5 (p17-p24 > "Bastante"), GAD-7 (p27-p33), PHQ-9 (p35-p43), ideación
suicida (p45-p49 > 0), consumo de tabaco/alcohol/cannabis/otras sustancias, y persistencia de
síntomas TDAH (p174). Cada condición se recorta a un máximo de 100% al final (`min($x*100, 100)`).
Devuelve dos strings ya formateados como fragmento de objeto JS literal (`"Diabetes: 12, ..."`),
que es exactamente lo que `riesgos_salud.php`/`riesgos_salud_mental.php` interpolan crudo dentro
de `{ ... }` en el `<script>`.

**El resultado de `calculaProbas()` nunca se guarda en base de datos** — los dos comentarios
`//guarda en BD` en `usuario.php` están ahí pero no hay código debajo que lo haga. Esto significa
que, mientras el recálculo oficial no corra, cada carga de página recalcula desde cero (consistente
para el mismo usuario porque las respuestas no cambian, pero **es un algoritmo completamente
distinto** al oficial — puede mostrar un perfil de riesgo distinto al que luego calcule el motor
de `12-recalculo-y-scoring.md` una vez que corra, causando que el número "salte" de un día a otro
sin que el usuario haya hecho nada).

## Detalle: `datos_personales.php`

Tarjeta + modal editable (peso/estatura/edad/sexo/alergias/enfermedades/discapacidad), guarda vía
AJAX a `php/metodos/actualizar_datos_personales.php` (87 líneas — leído en una revisión de
cobertura posterior). Si el estudiante nunca edita nada, la tarjeta usa peso/estatura del
cuestionario de salud física (`p4`/`p5`) con defaults de 70 kg / 170 cm si faltan.

**`php/metodos/actualizar_datos_personales.php` — detalle**: buena noticia frente a la duda que
había quedado abierta — **sí filtra correctamente por sesión** (`$id = intval($_SESSION['id'])`,
nunca toma un id del `$_POST`), así que no hay IDOR aquí. Crea su propia tabla
`a_datos_personales` con `CREATE TABLE IF NOT EXISTS` en cada request (mismo patrón de "migración
embebida en el handler" ya visto en `atencion.php`/`atencion_api.php`, sección 10). Hace
`UPSERT` manual (`SELECT` para decidir `UPDATE` vs `INSERT`, sin `ON DUPLICATE KEY` pese a tener un
`UNIQUE KEY` en `usuario_id` — funciona, pero es una condición de carrera teórica si el mismo
usuario dispara dos guardados simultáneos). `peso`/`estatura`/`edad`/`id` se interpolan directo en
el SQL como número (sin prepared statements, pero pasados por `floatval()`/`intval()` antes, así
que el riesgo de inyección es bajo); `sexo`/`alergias`/`enfermedades`/`discapacidad` sí usan
`mysqli_real_escape_string()`. Validación server-side mínima: solo exige peso/estatura/edad > 0,
nada limita rangos superiores razonables (un peso de 99999 kg pasaría).

## Detalle: `unapdi.php`

No es un cálculo ni depende del usuario — es una tarjeta de contacto estática de la **Unidad para
la Atención a Personas con Discapacidad (UNAPDI)** de la UNAM (teléfono, correo
`unapdi@dgaco.unam.mx`, horario, ubicación en Ciudad Universitaria con enlace a Google Maps).
Se muestra a todos los usuarios por igual, sin relación con la respuesta de discapacidad que el
propio sistema ya tiene guardada en `a_datos_personales`/cuestionario — no hay personalización ni
siquiera para quienes reportaron una discapacidad.

## Detalle: `atencion_psicologica.php`

Flujo de opt-in para contacto de un profesional de salud vía WhatsApp: si el estudiante no ha dado
consentimiento (`$c_si` falso), muestra un switch que, al activarse, hace `POST` a
`php/metodos/consentimiento.php` con `id` (tomado de `$_SESSION['id']`, pero embebido como literal
JS en la página — un usuario podría interceptar/alterar esa petición en el navegador antes de que
salga). Si ya hay consentimiento, muestra el número de WhatsApp de contacto y, si ya se le asignó
un terapeuta (`$t_si > 0`, de `a_usuario` vía `a_consentimiento.atiende`), su nombre. Hay una
variable muerta: `$id_paciente = substr($id, 0, -2)` se calcula en la rama "aún no tienes
profesional asignado" pero nunca se usa después.

## Sección "IA" (menú/ejercicio/sueño) — actualmente deshabilitada

`menu.php`, `ejercicio.php` y `sueno.php` están completos y funcionales en el código (textarea de
prompt libre → `fetch` POST a `api/generate{Menu,Workout,SleepRoutine}.php` → cards de resultado),
pero el `<div id="section-ia">` que las contiene está comentado en `usuario.php` — hoy ningún
estudiante las ve desde el dashboard. El límite de "1 por día" que muestran en el texto (aunque
los mensajes dicen "2") se aplica **solo en el navegador** vía `localStorage` — se resetea con solo
borrar el storage o usar otra pestaña/incógnito; cualquier control de abuso real tendría que vivir
del lado servidor en los endpoints de `api/` (documentados en `08-plato-nutricion.md`).

## Hallazgos de seguridad/calidad

1. **PII/dato de prueba hardcodeado en producción**: `usuario.php` tiene
   `$cuenta == '306070211' ? 'Motriz' : ''` — un número de cuenta real específico embebido como
   caso especial en el código fuente. Debería ser un dato en base de datos, no una constante en
   el código.
2. **Interpolación cruda en `<script>` sin `json_encode`**: `riesgos_salud.php` y
   `riesgos_salud_mental.php` insertan `$texto_riesgos_fisica`/`$texto_riesgos_mental` (columna de
   BD o salida de `calculaProbas()`) directo dentro de `{ <?php echo ... ?> }` en un bloque
   `<script>`, sin escapar. No se identificó una ruta de inyección explotable en esta sección (el
   contenido es numérico, generado server-side), pero es un patrón fragil — cualquier cambio futuro
   que permita contenido menos controlado en la columna `riesgos` se convertiría en XSS
   almacenado. Debería usarse `json_encode()`.
3. **Dos algoritmos de riesgo distintos y no sincronizados**: el heurístico multiplicativo de
   `probas.php` (fallback, no persistido) puede mostrar números diferentes a los que luego calcule
   el motor oficial (`12-recalculo-y-scoring.md`) para el mismo usuario — confirmar con esa sección
   si esto es un comportamiento esperado/transitorio o un bug real de doble fuente de verdad.
4. **Falta de defensa en profundidad en los partials de `usuario/`**: ninguno de los 14 archivos
   de `usuario/` valida sesión por sí mismo — todos asumen que solo se cargan vía `require()` desde
   `usuario.php`, que ya validó. Si la configuración del servidor permitiera acceso HTTP directo a
   `usuario/*.php`, se renderizarían con variables no definidas (avisos PHP, no un crash, y sin
   fuga clara de datos de otros usuarios en los archivos revisados aquí) — de todas formas es una
   capa de defensa ausente, mismo patrón que vale la pena revisar de forma consistente en el resto
   de la app.
5. **Posible IDOR a confirmar en otra sección**: `atencion_psicologica.php` envía un `id`
   (derivado de sesión, pero manipulable en el navegador una vez embebido en el HTML/JS) a
   `php/metodos/consentimiento.php` vía POST. Este archivo no se revisó aquí — se recomienda que
   quien documente `php/metodos/` confirme si ese endpoint re-valida el id contra `$_SESSION` o
   confía en el valor recibido.
6. **Duplicación de código**: el bloque completo del modal `#modalContenidos` + función
   `carga_material()` (visor de video/PDF/imagen) está copiado y pegado idéntico entre
   `materiales.php` y `bibliografia.php` — candidato a extraer a un partial común.
7. `alimentacion.php` es contenido 100% estático e idéntico para todos los usuarios, pese a que
   existe un cuestionario completo de salud alimentaria (`04-cuestionario-salud-alimentaria.md`)
   que en teoría podría alimentar recomendaciones personalizadas — no hay ninguna conexión entre
   ambos, es un consejo genérico igual para cualquier estudiante.
