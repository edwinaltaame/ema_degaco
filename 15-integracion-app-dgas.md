# 15 — Integración EMA ↔ app-dgas

## Resumen del hallazgo principal

La integración **no es una llamada HTTP/API** hacia el backend Laravel `app-dgas` (a diferencia de
lo que se hipotetizaba en `00-indice-y-arquitectura-general.md`). Es una **replicación cruda de
tablas MySQL, servidor a servidor, en el mismo host**: `sync_ema_to_dgas.php` conecta dos veces al
mismo `mysqli_connect($db_host, ...)` (`$db_host = "localhost"`), una vez apuntando a la base
`ema` (origen) y otra a una base **`ema_dgas`** (destino) — ambas viven en el mismo servidor
MySQL. No hay ningún endpoint REST, token de API, ni petición saliente por red; la única
"autenticación" es la misma credencial root de MySQL ya documentada en `00-indice...`. Aquí el
campo de contraseña en el archivo real **sí es el placeholder saneado en origen** por quien
entregó el export (no un valor real) — ver la corrección en `00-indice-y-arquitectura-general.md`
para el contraste con `php/apigetuser.php`, que sí contiene una credencial real no saneada.

**No se pudo confirmar que el Laravel `app-dgas` real lea de esa base `ema_dgas`.** El `.env` de
este repo local (`app-dgas/src/.env`) tiene `DB_DATABASE=apidb`, no `ema_dgas`. Puede que la
configuración de producción sea distinta a la de este `.env` de desarrollo — **queda como
pregunta abierta a confirmar con quien administra el despliegue real de `app-dgas`**, no se
inventa una respuesta. Lo que sí se confirmó con grep dirigido (`app.ema.unam`, `sync_ema`,
substring `ema` con límites de palabra) es que **el código fuente de `app-dgas/src/app/` no
contiene ninguna referencia a EMA ni a esta integración** — ninguna ruta, servicio ni controlador
Laravel consume esto activamente vía código; si algo lo usa, sería por acceso directo a esa base
`ema_dgas` desde fuera del código versionado (herramienta externa, vista SQL, otro proceso no
incluido en este repo).

## Qué hace exactamente `sync_ema_to_dgas.php`

Archivo único, raíz de `ema_dgaco/html/`, 219 líneas. Pensado para cron:
```
0 2 * * * /usr/bin/php /var/www/ema/sync_ema_to_dgas.php >> /var/www/ema/logs/sync.log 2>&1
```
(no se pudo confirmar si ese crontab está realmente instalado en producción — el repo entregado
no incluye configuración de cron, solo el comentario en el propio script).

Por cada tabla en la lista `$tablas`, en este orden, hace:
1. `SHOW TABLES LIKE` en origen — si no existe, la salta con advertencia (no aborta el resto).
2. `SHOW CREATE TABLE` en origen para capturar el DDL exacto.
3. **`DROP TABLE IF EXISTS` en destino** (¡completa, no un TRUNCATE ni un merge!).
4. Recrea la tabla en destino con el DDL capturado.
5. `SELECT *` completo en origen, e inserta en destino en lotes de 500 filas
   (`mysqli_real_escape_string` por valor — correcto, sin inyección SQL en esta parte, ya que los
   nombres de tabla vienen de un array fijo en el propio código, no de input externo).

**Tablas realmente sincronizadas** (el array `$tablas` real, líneas 27-32):
- `a_usuario`
- `r_salud_fisica_ema`
- `r_salud_mental_ema`
- `r_salud_alimentaria_plato_ema`

**Discrepancia entre el comentario de cabecera y el código real**: el docblock (líneas 5-11) dice
que se sincronizan `a_usuario`, `cs_salud_fisica_ema`, `cs_salud_mental_ema`,
`r_salud_fisica_ema`, `r_salud_mental_ema` — es decir, el comentario **incluye las tablas de
definición `cs_*`** (esquema de preguntas, cubierto en `01-motor-cuestionarios.md`) **y omite**
`r_salud_alimentaria_plato_ema`. El código real hace justo lo opuesto: sincroniza
`r_salud_alimentaria_plato_ema` pero NO sincroniza ninguna tabla `cs_*`. El comentario está
desactualizado respecto al código — quien lea solo el docblock se llevaría información falsa
sobre qué datos llegan a `ema_dgas`.

## Dirección y "fuente de verdad"

Unidireccional: `ema` (origen, escritura real de la app EMA) → `ema_dgas` (destino, espejo de solo
lectura reconstruido cada noche). No hay camino de vuelta — nada en este script ni en el código
Laravel revisado escribe de regreso hacia `ema`.

## Manejo de errores

- Por tabla: si falla un paso, se loguea el error y se pasa a la siguiente tabla (`continue`),
  nunca aborta todo el proceso por el fallo de una sola tabla.
- Si falla un lote de inserción (500 filas), se loguea el error pero **el conteo de "registros
  insertados" no incluye ese lote fallido y el script sigue con el siguiente lote** — es decir,
  una sincronización puede terminar "exitosa" (`tablas_fallidas == 0`, exit code 0) con datos
  parciales si solo algunos lotes de inserción fallaron a mitad de una tabla que sí pudo
  DROP+CREATE correctamente. No hay alerta más allá del log de texto plano y el exit code de
  cron (útil solo si algo monitorea ese exit code o el contenido del log).
- No hay reintento automático.

## Ventana de inconsistencia / riesgo de pérdida de datos

Como cada tabla se **elimina por completo antes de recrearse**, durante la ejecución (potencialmente
varios segundos a minutos según volumen) la tabla destino queda momentáneamente inexistente y
luego vacía hasta que termina el `INSERT` del último lote. Cualquier proceso que lea `ema_dgas`
durante esa ventana (2 AM según el cron sugerido, tráfico bajo pero no garantizado cero) puede ver
errores de tabla inexistente o resultados vacíos. Además, si alguna vez algo llega a escribir
directamente en las tablas de `ema_dgas` fuera de este script, esos cambios se **pierden por
completo** en la siguiente corrida (DROP TABLE no distingue entre "regenerar desde cero" y
"preservar cambios locales").

## Hallazgos de seguridad/calidad

1. **Credencial root de MySQL hardcodeada en texto plano** en el propio script (mismo patrón que
   `php/metodos/conect.php`, ya reportado en `00-indice-y-arquitectura-general.md`) — aquí
   además usada contra DOS bases de datos con el mismo usuario root, ampliando el radio de
   impacto si el archivo se filtra.
2. **Docblock desactualizado respecto al array real de tablas sincronizadas** (ver arriba) — quien
   confíe en el comentario para saber qué datos existen en `ema_dgas` se equivoca en 3 de 5
   tablas.
3. **No hay confirmación de que `app-dgas` (Laravel) realmente use `ema_dgas`** — el `.env` del
   repo local apunta a `apidb`. Si en producción tampoco apunta a `ema_dgas`, este script entero
   podría estar sincronizando datos que nadie consume (trabajo/carga en el servidor sin propósito
   activo) — o, si sí se usa por fuera del código versionado, representa una dependencia oculta no
   documentada en ningún lugar del código Laravel. Recomendación: confirmar con el equipo de
   infraestructura/DevOps qué lee realmente esa base en producción.
4. **DROP + recreate completo cada noche, sin transacción que envuelva todo el proceso por tabla**
   — una corrida interrumpida a la mitad dinput deja la tabla destino en un estado a medias
   (creada pero con inserciones parciales) sin ningún mecanismo de rollback.
5. Éxito reportado (`tablas_fallidas == 0` → exit 0) no garantiza que **todos los registros** se
   copiaran — solo garantiza que ninguna tabla falló por completo; fallos de lotes individuales de
   inserción quedan "silenciados" dentro de una corrida marcada como exitosa.
