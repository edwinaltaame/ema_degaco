# 09 — Panel administrativo (roles, dashboard, overrides, búsqueda, impersonar)

Archivos cubiertos: `panel.php` (raíz), `php/metodos/panel.php`, `php/metodos/panel/precalcular.php`,
`php/metodos/panel/precalcular_entidad.php`, `php/metodos/panel/casos_detectados.php`,
`admin_overrides.php`, `php/metodos/overrides_api.php`, `busqueda.php`, `php/metodos/busqueda.php`,
`php/metodos/impersonar.php`, `php/metodos/dejar_impersonar.php`.

## Roles y cómo se verifican

Todo gira sobre `$_SESSION['privilegios']` (entero, fijado en `login.php`, ver `11-autenticacion-y-alta.md`):

| privilegios | Página de entrada | Función |
|---|---|---|
| 1 | `panel.php` | Admin general — ve todos los planteles, puede impersonar |
| 3 | `admin_overrides.php` | Admin de overrides de inscripción (único acceso a ese módulo) |
| 4 | `panel.php` (acotado por `plantel_asignado`) | Admin de entidad/plantel |
| 1 o 4 | `busqueda.php` | Ambos pueden buscar, 4 queda acotado a su plantel |

No hay tabla de roles/permisos en BD: es un entero comparado con `==` en cada archivo, sin
capa de autorización centralizada. Cada página vuelve a implementar su propio `if ($p == N)`.

## Dashboard (`panel.php` → `php/metodos/panel.php`)

`panel.php` (raíz) sí valida `$p == 1 || $p == 4` antes de renderizar el shell (loader +
`<div id="panel">` vacío). El contenido real llega por **AJAX POST a `php/metodos/panel.php`**,
que arma:
- Tabla "Participantes por Plantel" — cantidad, % del total, y **"Riesgo Suicidio"** (conteo y %)
  por plantel, leída de una tabla precalculada `panel_planteles` (no en vivo).
- Incluye inline (`require`) `panel/casos_detectados.php`, que agrega más desgloses (ver abajo).
- Estado DGAE (cuántas cuentas están validadas vs. no) vía `COUNT(*) FROM a_usuario WHERE dgae = 0/1`.
- Botón "Ver" por plantel (visible solo si `$es_admin_general && !$esta_impersonando`) que hace
  `POST` a `impersonar.php`.

Los números que ve el admin **nunca se calculan al vuelo sobre las tablas de respuestas**: se leen
de tablas espejo (`panel_planteles`, `panel`, `panel_entidad`) que dos scripts CLI regeneran por
separado — ver siguiente sección. Si esos jobs no corrieron, `panel.php` simplemente muestra ceros
y deja un `error_log()`, no hay fallback a cálculo en vivo.

### Precálculo — `precalcular.php` y `precalcular_entidad.php`

Ambos son **scripts CLI puros** (comentario explícito: `// Ejecutar: php precalcular.php [--quiet]`),
sin ningún chequeo de sesión — no están pensados para HTTP. `panel.php` lo confirma con el texto fijo
"Actualización diaria a las 00:00 hrs": son cron jobs.
- `precalcular.php` (1,688 líneas) llena la tabla `panel` (global) y `panel_planteles` (por plantel):
  totales de participantes, tiempos promedio, riesgo alto, completitud física/mental. La fórmula de
  riesgo/puntaje en sí (qué hace que alguien cuente como "riesgo_alto") se documenta en
  `12-recalculo-y-scoring.md`, no aquí — este archivo solo AGREGA/cuenta resultados ya calculados en
  otro lado.
- `precalcular_entidad.php` (456 líneas) hace lo mismo pero agrupado en `panel_entidad`, para que
  los admins de privilegio 4 vean su plantel filtrado sin tener que agregar en vivo.
- Ambos tienen su propia conexión `mysqli` hardcodeada (mismo patrón de credencial root que el
  resto de la app, saneada a un placeholder en este export — ver nota en
  `00-indice-y-arquitectura-general.md`) en vez de reusar `php/metodos/conect.php` —
  inconsistencia menor.
- **Riesgo**: al vivir dentro de `html/php/metodos/panel/` (ruta servida por el webserver) y no
  tener guarda `php_sapi_name() === 'cli'`, nada impide que alguien los dispare por HTTP
  (`GET /php/metodos/panel/precalcular.php`) sin autenticarse — recorrería toda la BD y regeneraría
  las tablas de panel bajo demanda, sin límite de frecuencia.

### `casos_detectados.php` — desglose de riesgo

Incluido inline por `php/metodos/panel.php` (no es un endpoint HTTP propio). Lee la fila más
reciente de `panel` o `panel_entidad` (según si hay `$filtro_plantel_panel`) y arma tarjetas/tablas
de desglose por categoría — ej. sustancias (`sust_tabaco`, `sust_alcohol`, `sust_cannabis`,
`sust_cocaina`, `sust_estimulantes`, `sust_inhalantes`, `sust_sedantes`, …). **No expone listados de
personas** (nombre/cuenta) — todo son conteos agregados ya materializados por los scripts de
precálculo. La identificación de un caso individual concreto ocurre en otro módulo
(`10-atencion-clinica.md`), no aquí.

## Búsqueda (`busqueda.php` → `php/metodos/busqueda.php`)

Formulario simple (número de cuenta, 9 dígitos, validado en JS) que dispara `$.load()` a
`php/metodos/busqueda.php` en cada tecla. El handler:
- Sí valida sesión/plantel correctamente: usa `SELECT * FROM a_usuario WHERE cuenta = ?` con
  prepared statement, y si es admin de entidad (plantel_asignado no vacío) verifica que
  `row['plantel']` coincida/contenga el plantel asignado antes de mostrar nada — control de acceso
  correcto aquí, a diferencia del panel.
- Vuelca **todas las columnas** de `a_usuario` en una tabla genérica campo→valor, escapadas con
  `htmlspecialchars()`.
- **Hallazgo funcional, no solo de seguridad**: encima de esa tabla real, imprime 4 "tarjetas
  prioritarias" (Alergias, Enfermedades Conocidas, Salud Mental, Discapacidad) cuyo contenido es un
  **array PHP hardcodeado idéntico para cualquier cuenta que se busque** (`'Penicilina, mariscos'`,
  `'Diabetes tipo 2, hipertensión arterial'`, `'Ansiedad controlada, seguimiento psicológico
  trimestral'`, `'Motriz'` — literales fijos, no leídos de `$row`). Cualquier admin que use el
  buscador ve exactamente esos mismos 4 datos clínicos "de muestra" para **cualquier** estudiante
  que consulte, presentados con el mismo diseño de tarjeta que el resto de datos reales — esto no
  es una fuga de datos de otra persona (el texto es siempre igual, no viene de BD), pero es un
  riesgo de seguridad del paciente si personal clínico llega a confundirlo con el perfil real de la
  persona que está buscando.

## Overrides de inscripción (`admin_overrides.php` + `overrides_api.php`)

Permite (solo privilegio 3) forzar el alta de una cuenta sin pasar por la validación DGAE — CRUD
completo sobre la tabla `a_override` (agregar/activar-desactivar/eliminar), consumido por
`php/metodos/alta.php` como puerta de escape para cuentas de prueba (ver `11-autenticacion-y-alta.md`).
Es, junto con `busqueda.php`, de los módulos **mejor escritos** de todo el panel: `overrides_api.php`
sí valida `$_SESSION['privilegios'] != 3` al inicio de cada acción, usa `mysqli->prepare()` en las
4 operaciones (list/add/delete/toggle), valida formato de cuenta (regex `\d{6,12}`) y correo
(`FILTER_VALIDATE_EMAIL`) en servidor, y el JS escapa salida con un helper `escapeHtml()` propio
antes de inyectar al DOM.

## Impersonar (`impersonar.php` / `dejar_impersonar.php`)

**No es "iniciar sesión como un estudiante"** — es cambio de alcance administrativo: un admin
general (privilegio 1) pasa a ver el panel con `privilegios = 4` y `plantel_asignado` fijado al
plantel elegido, para revisar el dashboard "como lo vería" un admin de esa entidad. Implementación:
- `impersonar.php`: valida `privilegios == 1` y que no haya ya una impersonación activa (no permite
  anidar), guarda `privilegios_original`/`plantel_asignado_original`/`nombre_original`/
  `cuenta_original` dentro de `$_SESSION['impersonando']`, y sobreescribe la sesión activa.
  Recibe `$_POST['plantel']` como **texto libre** (el nombre completo del plantel, tal como aparece
  en el array hardcodeado `$planteles` de `panel.php`) sin validarlo contra ese catálogo — no
  rompe nada porque solo se usa para filtrar/mostrar (`LIKE %valor%`), pero técnicamente cualquier
  string llega a `plantel_asignado`.
  - Solo protege el redirect en `panel.php` (banner morado fijo "Estás viendo como: X" + botón
    "Volver a Admin"), pero, igual que el resto de endpoints de este módulo,
    `php/metodos/panel.php` NO vuelve a comprobar sesión — ver hallazgo de seguridad 1.
- `dejar_impersonar.php`: restaura los 4 valores guardados y borra `impersonando`. Sencillo,
  sin bugs aparentes.
- **No hay auditoría**: ninguna de las dos operaciones escribe una fila en ninguna tabla de log —
  no queda registro de qué admin impersonó qué plantel ni cuándo, solo vive en la sesión mientras
  dura.

## Hallazgos de seguridad / calidad

1. **Control de acceso solo en la página contenedora, no en los endpoints de datos reales** (mismo
   patrón que ya reportaron los compañeros de `01-motor-cuestionarios.md` y
   `11-autenticacion-y-alta.md` — queda confirmado como patrón recurrente de la app, no un caso
   aislado). `panel.php` (raíz) sí valida `privilegios == 1 || 4`, pero el contenido real se sirve
   por AJAX desde `php/metodos/panel.php`, y **ese archivo no vuelve a comprobar `$_SESSION`
   en absoluto** — solo la lee para decisiones cosméticas (mostrar o no el botón "Ver"/impersonar).
   Un POST directo y no autenticado a `php/metodos/panel.php` devuelve igual la tabla completa de
   participantes y **conteos de riesgo de suicidio por plantel**. `casos_detectados.php`, incluido
   desde ahí, hereda el mismo problema.
2. Los dos scripts de precálculo (`precalcular.php`, `precalcular_entidad.php`) están pensados
   para CLI/cron pero viven en una ruta servida por el webserver sin guarda de entorno — disparables
   por HTTP sin autenticación, permitiendo forzar un recálculo completo de BD a demanda.
3. `busqueda.php`/`php/metodos/busqueda.php` sí implementan control de acceso y prepared statements
   correctamente — **pero** muestran datos clínicos de "Alergias/Enfermedades/Salud Mental/
   Discapacidad" que son texto hardcodeado idéntico para cualquier cuenta, no datos reales del
   usuario buscado — riesgo de confusión clínica, no de fuga de datos de terceros.
4. `admin_overrides.php`/`overrides_api.php` es el módulo con mejores prácticas de todo lo revisado
   en esta sección (auth + prepared statements + validación server-side + escape de salida
   consistentes) — vale la pena usarlo como referencia de patrón correcto al corregir el resto.
5. `impersonar.php`/`dejar_impersonar.php` no dejan ningún rastro de auditoría (quién impersonó,
   qué plantel, cuándo) — sí tienen los controles de acceso básicos correctos (solo privilegio 1,
   no anidable), pero conviene agregar un log si esta función se usa para revisar datos sensibles
   por entidad.
