# 14 — Cubos EMA (explorador de datos / API pública)

Archivos: `ema_dgaco/html/cubos/index.php` (1,062 líneas, UI de administrador), `api.php`
(1,085 líneas, backend), `get_columns.php` (19 líneas, script de desarrollo), `docs.php`
(752 líneas, documentación interactiva de la API con playground), `script.js` (1,180 líneas),
`styles.css`/`shared-styles.css` (CSS, no auditado en profundidad).

## Qué es

No es un módulo interno de administración como sugería su nombre — es una **API REST pública
("Cubos EMA v2.0")** para consultar datos de salud del EMA, con su propia documentación
interactiva (`docs.php`, con playground ejecutable en el navegador) y una UI de exploración tipo
tabla dinámica (`index.php`) que consume esa misma API. `index.php` es simplemente el cliente más
vistoso de `api.php`; cualquiera puede hablarle directo a `api.php` con `curl`, como el propio
`docs.php` enseña a hacer.

Base URL documentada: `https://app.ema.unam.mx/cubos/api.php`.

## Control de acceso: NINGUNO en ninguno de los 4 archivos

Se buscó explícitamente `session_start`/`$_SESSION`/`privilegios`/`login` en los 4 archivos PHP
del módulo — cero resultados en los cuatro. A diferencia de `panel.php`/`atencion.php` (que sí
verifican `$_SESSION['privilegios']`, aunque con fugas puntuales), **este módulo no verifica
sesión en absoluto, en ninguna de sus páginas ni en su API**. No es un descuido aislado: es
consistente con el diseño — el propio `docs.php` documenta la mitad de los endpoints como
"públicos, sin autenticación" de forma intencional. El problema no es que falte un `if`, es que
el endpoint `query` (ver abajo) expone más de lo que "público" debería significar aquí.

## Endpoints y su exposición real

`api.php` despacha por `action` (via `$_POST`/JSON body o `$_GET`):

| Acción | Auth requerida (según docs.php) | Qué hace en realidad |
|---|---|---|
| `docs` | No | Devuelve la documentación en JSON |
| `schema` | No | Lista de campos de `r_salud_mental_ema` (p1-p228 + subcampos) o `r_salud_fisica_ema` (p1-p127 + subcampos) |
| `demographics` | No | Agregados (conteo por estado/sexo/sistema/nivel/alcaldía) de usuarios con al menos un EMA completado — sí es agregado real, no fila por fila |
| **`query`** | **No** | **Devuelve filas individuales, sin filtrar por usuario, de `r_salud_mental_ema` o `r_salud_fisica_ema` — ver hallazgo crítico abajo** |
| `validate_token` | Token (pero no rechaza sin uno, solo informa `valid:false`) | Verifica si un token de activación es válido |
| `user_info` | Token válido | Datos personales completos del dueño del token (CURP, correos, teléfonos, domicilio) |
| `user_emas` | Token válido | Metadatos de los EMAs del dueño del token (`WHERE id = '$userId'`, `$userId` forzado a `(int)` antes de interpolar —sin inyección) |
| `user_results` | Token válido | Respuestas completas de un EMA del dueño del token, con whitelist de campos (`array_intersect` contra `getFieldsSaludMental()`/`Fisica()`) y prepared statement — bien hecho |

Los 4 endpoints autenticados (`user_*`) sí están correctamente acotados al usuario dueño del
token (`requireAuth()` + `WHERE id = ...`, con el id forzado a entero antes de usarse). No hay
IDOR ahí.

## Hallazgo crítico: `action: query` es un volcado masivo público de respuestas individuales

`buildQuery()` (línea 702) arma:

```sql
SELECT <campos> FROM `r_salud_mental_ema` WHERE 1=1
  [AND fecha >= ...] [AND fecha <= ...]
ORDER BY fecha DESC
LIMIT <1-10000>
```

**No hay ningún `WHERE id = ...` ni equivalente.** No requiere token. Los "campos" se validan
contra una whitelist real (`array_intersect` contra `getFieldsSaludMental()`/`Fisica()`,
más `mysqli_real_escape_string` sobre cada nombre ya validado) — así que no es una inyección SQL,
el mecanismo de construcción de query en sí está bien hecho. El problema no es técnico-SQL, es de
**diseño de acceso a datos**: cualquiera, sin cuenta ni token, puede pedir `fields: ["*"]`-equivalente
(pidiendo la lista completa de p1-p228) y recibir hasta 10,000 filas por llamada, repetible sin
límite de tasa visible, paginando por rango de fechas para barrer toda la tabla histórica.

Eso son las respuestas completas, pregunta por pregunta, de exposición a violencia física/sexual,
PCL-5, riesgo suicida (`p49`), consumo de sustancias (ASSIST) y TDAH/TOD/SCOFF de **todos los
usuarios que han completado el EMA de salud mental** — o el equivalente físico (antropometría,
dolor, signos vitales). Los arrays de anonimización (`'anonymize' => []` en `$datasets_config`,
líneas 662 y 667) están **declarados pero vacíos** en ambos datasets — el código tiene el
mecanismo de hashing listo (`executeQuery()` ya sabe aplicar `ANO_` + SHA-256 si la config lo
pide) pero nunca se activó para ningún campo.

Mitigante parcial: el campo `id` (llave hacia `a_usuario`) **no está** en `getFieldsSaludMental()`/
`Fisica()`, así que `query` no permite unir directamente una fila de respuestas con la identidad
del estudiante en la misma llamada. Sí devuelve `id_ema` y `fecha`. La app llama a esto
"datos anonimizados" en su propia documentación (`docs.php` línea 250: "Permite consultar datos
anonimizados") — es más preciso decir que son **pseudónimos, no anónimos**: no hay nombre en la
fila, pero el contenido es rico y específico por persona (228 respuestas puntuales), y re-identificación
por correlación de fecha/patrón de respuestas con otras fuentes (ej. el propio endpoint
`demographics`, que si acota por fecha puede acotar el universo de candidatos por plantel/entidad)
no está descartada — no se auditó cuán factible es en la práctica, pero el diseño no la previene.

## `get_columns.php`: mismo patrón de script de desarrollo sin protección

19 líneas, sin ningún control de acceso, hace `SHOW COLUMNS FROM r_salud_mental_ema` y
`SHOW COLUMNS FROM a_usuario` y las imprime en texto plano. Filtra únicamente **nombres y tipos de
columna** (no datos), pero expone el esquema completo de la tabla de usuarios (incluye columnas
como `curp`, `token`, columnas de domicilio) a quien sea que pueda alcanzar la URL — mismo patrón
ya visto en `dgae.php` y `debug_plato.php` (auditados en otras secciones): script de
desarrollo/debug olvidado en el árbol de producción sin gate de acceso.

## Relación con el resto de la app

Es una herramienta aislada: no se encontró ningún otro módulo de EMA que dependa de `cubos/` (no
hay `require`/`include` cruzados desde fuera de la carpeta). Consume las mismas tablas
(`r_salud_mental_ema`, `r_salud_fisica_ema`, `a_usuario`) que el resto de la app pero por su
propia ruta de acceso, con su propia lógica de autenticación por token (distinta del sistema de
sesión con `$_SESSION['privilegios']` que usa el resto del sitio — el token aquí es el mismo token
de activación de cuenta que se documentó como comprometible en `11-autenticacion-y-alta.md`, lo
que significa que romper ese token no solo permite tomar la cuenta, también da acceso completo a
`user_info`/`user_results` de la víctima vía esta API).

## Hallazgos de seguridad/calidad

1. **Crítico** — `action: query` en `cubos/api.php` permite a cualquiera, sin autenticación,
   descargar en volumen (hasta 10,000 filas/llamada, sin límite de llamadas visible) las
   respuestas individuales completas de los cuestionarios de salud mental y física de todos los
   usuarios, incluyendo ítems de violencia, riesgo suicida y consumo de sustancias. Los campos de
   anonimización están definidos en el código pero configurados vacíos para ambos datasets.
2. **Alto** — `get_columns.php` expone sin control de acceso el esquema completo de
   `a_usuario` (incluye `curp`, `token`, domicilio) y `r_salud_mental_ema` — script de desarrollo
   dejado en producción.
3. **Medio** — El token de autenticación de esta API es el mismo token de activación de cuenta ya
   señalado como derivable/hardcodeado en `11-autenticacion-y-alta.md`; comprometer ese token no
   solo permite iniciar sesión como la víctima, también da acceso vía esta API a sus datos
   personales completos (`user_info`) y resultados (`user_results`).
4. Positivo: los 4 endpoints autenticados (`user_info`/`user_emas`/`user_results`/
   `validate_token`) sí acotan correctamente por `id` del token, con prepared statements en el
   camino más sensible (`getUserResults`). El mecanismo de whitelist de campos en `query` y
   `user_results` está bien implementado contra inyección SQL clásica — el problema aquí es de
   autorización/exposición de datos, no de sintaxis SQL.
5. Nota menor: `docs.php`/`index.php` cargan varias librerías desde CDNs externos
   (`cdnjs.cloudflare.com`) sin integridad de subrecurso (`integrity`/SRI) — consistente con el
   patrón ya visto en `php/head.php` (sección 17).
