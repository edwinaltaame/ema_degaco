# 10 — Módulo de Atención Clínica

Cubre: `atencion.php` (raíz, 2,326 líneas — el archivo más grande de toda la app) y
`php/metodos/atencion_api.php` (391 líneas, su backend AJAX).

## Qué es

Un tablero **kanban** para que personal de salud (`$_SESSION['privilegios'] == 2`, rol
"atendedor") dé seguimiento a estudiantes marcados como caso de **riesgo inminente** por el
cuestionario de Salud Mental. Cada tarjeta representa una cuenta de estudiante; se arrastra entre
columnas de estado, se le agregan notas de bitácora y archivos adjuntos, y se cierra cuando el
caso se resuelve.

**Disparador clínico del módulo** (línea 83 de `atencion.php`, tabla `r_salud_mental_ema`):

```sql
WHERE sm.p45 = 1 AND sm.p46 = 1 AND sm.p47 = 1 AND sm.p48 = 1 AND sm.p49 = 1
  AND sm.id NOT IN (SELECT cuenta FROM a_atencion_casos WHERE activo = 1)
```

Una cuenta cae en la columna **"Pendiente"** cuando sus 5 respuestas p45–p49 del cuestionario de
Salud Mental son exactamente `1`, y no tiene ya un caso activo abierto. Este documento no
determina qué preguntas son p45–p49 en términos clínicos (batería de riesgo suicida/autolesión,
a confirmar) — cruzar con `03-cuestionario-salud-mental.md` para el enunciado exacto de esos 5
ítems; sería valioso agregar esa referencia cruzada allí.

## Estructura de `atencion.php`

No usa un dispatcher de "acciones" (`$_GET['accion']`) como otros módulos — es una sola página
que, si pasa el gate de privilegios, arma **todo el tablero de una vez** server-side y luego deja
las interacciones (cambiar estado, notas, archivos) a `atencion_api.php` vía `fetch()`.

| Líneas | Qué hace |
|---|---|
| 1–7 | `session_start()`, lee `$_SESSION['privilegios']`, `id`, `nombre` |
| 8 | Gate único: `if ($p == 2) { ... } else { header("Location: index.php"); exit(); }` — todo el archivo vive dentro de este `if` |
| 13–60 | **`CREATE TABLE IF NOT EXISTS`** para `a_atencion_casos`, `a_atencion_bitacora`, `a_atencion_archivos` — se ejecuta en cada carga de página (ver hallazgos) |
| 30 | Migración inline: normaliza registros con `estado` vacío/NULL a `'contacto'` |
| 65–93 | Query de **casos pendientes** (el disparador clínico de arriba) |
| 96–137 | `obtenerCasosPorEstado($ema, $estado)` — trae los casos ya en seguimiento por columna, con `LEFT JOIN` a `a_usuario` (datos de contacto) y al último `r_salud_mental_ema` de esa cuenta (por `MAX(fecha)`) |
| 139–146 | Llama esa función 8 veces, una por cada estado: `contacto`, `rechazo`, `sin_inscripcion`, `cita_programada`, `atencion`, `alta`, `sin_respuesta`, `sin_datos` (más "pendiente" que sale de la query separada) — 9 columnas del kanban en total |
| 148–161 | Lista de usuarios con `privilegios = 2` (para el selector "asignar a" y el filtro por atendedor) |
| 164–182 | `calcularEdad()`, `obtenerColorUsuario()` — helpers de presentación (color determinístico por `usuario_id % 15`) |
| 184–214 | Estadísticas agregadas por plantel (para el modal de estadísticas) |
| 217–1804 | HTML + CSS del tablero (9 columnas, tarjetas arrastrables, modales de detalle/bitácora/archivos/estadísticas) |
| 1804–2320 | JavaScript: `toggleMenu`, `togglePrivacy`, drag & drop (`handleDragStart/End/Over/Leave/Drop`), `cambiarEstado`, `abrirDetalle`, `cargarHistorialCuenta`, `cargarBitacora`, `guardarNota`, `cargarArchivos`, `subirArchivo`, `descargarArchivo`, `filtrarPorUsuario`, `actualizarContadores` — todas llaman a `php/metodos/atencion_api.php` por `fetch()` |

## `atencion_api.php` — dispatcher de acciones

Endpoint AJAX único, `switch ($action)` con 10 casos. Cada request:
1. `session_start()`, valida `$_SESSION['id']` existe **y** `$_SESSION['privilegios'] == 2` — re-chequea el gate de forma independiente a `atencion.php` (correcto: no confía solo en que el HTML que lo llama esté protegido).
2. Vuelve a correr los mismos 2 `CREATE TABLE IF NOT EXISTS` de `atencion.php` (duplicado literal).
3. Todo parámetro string se pasa por `mysqli_real_escape_string()`; todo parámetro numérico por `intval()` — consistente en las 10 acciones, sin excepciones vistas. A diferencia de otros módulos auditados en este proyecto (`guardar.php`, `login.php`), aquí el manejo de inputs está bien hecho.
4. Manejo de errores centralizado: `set_error_handler`/`set_exception_handler`/`register_shutdown_function` convierten **cualquier** warning/notice/fatal de PHP en una respuesta JSON genérica `{"success": false, "error": "Ocurrió un error..."}` con `display_errors` apagado — no filtra detalles internos al cliente (bien para no exponer stack traces), pero también significa que un simple *undefined array key* en cualquier parte del script aborta toda la operación con un mensaje genérico (ver hallazgos de calidad).

| Acción | Qué hace | Tabla(s) |
|---|---|---|
| `cambiar_estado` | Mueve una tarjeta de columna; si el nuevo estado es `pendiente`, desactiva el caso (`activo=0`) para que reaparezca en la query de pendientes; si viene de `pendiente`, crea el registro; si no, actualiza | `a_atencion_casos`, `a_atencion_bitacora` |
| `iniciar_atencion` | Crea el primer registro de un caso (chequea que no exista ya uno activo para esa cuenta) | idem |
| `agregar_nota` | Inserta una entrada de bitácora libre (tipo + descripción) | `a_atencion_bitacora` |
| `cerrar_caso` | Marca `activo=0`, `fecha_cierre=NOW()` | `a_atencion_casos`, `a_atencion_bitacora` |
| `obtener_bitacora` | Historial de notas de una cuenta (todas, no solo del caso activo) | `a_atencion_bitacora` |
| `obtener_historial_cuenta` | Igual, con join a `a_atencion_casos` para contexto de estado | idem |
| `obtener_casos_en_atencion` | Lista completa de casos activos (usado por el filtro/estadísticas) | `a_atencion_casos` |
| `subir_archivo` | Recibe el archivo en **base64 dentro del body POST** (`$_POST['contenido']`), lo decodifica y guarda como `LONGBLOB` en la fila | `a_atencion_archivos` |
| `obtener_archivos` | Lista metadatos de archivos de un caso (sin el contenido) | idem |
| `descargar_archivo` | Sirve el archivo con `Content-Disposition: attachment` | idem |

Las tres tablas custom (`a_atencion_casos`, `a_atencion_bitacora`, `a_atencion_archivos`) son
**propias de este módulo** — no existían en el diccionario/motor de cuestionarios documentado en
otras secciones. `a_usuario` (compartida con el resto de la app) se usa solo para JOIN de datos
de contacto/nombre, nunca se modifica desde aquí.

## Control de acceso

- **Nivel de página**: `$_SESSION['privilegios'] == 2` — todo lo demás redirige a `index.php`.
- **Nivel de API**: mismo chequeo, independiente, en `atencion_api.php`. Correcto.
- **Nivel de caso individual**: **no existe.** Cualquier usuario con `privilegios == 2` puede
  cambiar el estado, agregar notas, subir/descargar archivos y ver la bitácora de **cualquier**
  caso, sin importar si el `usuario_id` asignado es él mismo — el modelo de datos registra quién
  hizo cada acción (`usuario_id` en `a_atencion_bitacora`/`a_atencion_archivos`) pero no lo usa
  para restringir. Puede ser intencional (equipo de salud compartiendo casos) — confirmar con el
  equipo si el modelo real es "todo el equipo ve todo" o si debería ser por asignación.
- **No hay bitácora de lectura**: se registra quién *actuó* (cambió estado, agregó nota), pero no
  hay ningún registro de quién *consultó* el expediente/bitácora/archivos de un estudiante — solo
  auditoría de escritura, no de acceso.

## Hallazgos de seguridad/calidad

1. **Bug funcional probable — descarga de archivos rota.** `descargarArchivo()` en JS navega por
   GET: `window.location.href = 'php/metodos/atencion_api.php?action=descargar_archivo&id=...'`.
   Pero `atencion_api.php` línea 78 lee la acción exclusivamente de
   `$action = $_POST['action'] ?? '';` — en una navegación GET, `$_POST` está vacío
   independientemente de la query string, así que `$action` queda `''`, cae al `default:` y
   responde `{"success":false,"error":"Acción no válida"}` en vez de servir el archivo. El caso
   `descargar_archivo` sí lee `$_GET['id']` correctamente (línea 364) — solo el nombre de la
   acción se lee del array equivocado. Si esto es correcto, el botón de descarga nunca ha
   funcionado en producción. Vale la pena confirmarlo con una prueba manual antes de reportarlo
   como bug, pero la lectura del código es consistente con que esté roto.
2. **IDOR en descarga/lectura de archivos y bitácora.** Como se documenta arriba, no hay chequeo
   de pertenencia de caso — cualquier atendedor autenticado puede leer/descargar el material de
   cualquier caso conociendo o adivinando IDs autoincrementales. Nivel de riesgo depende de si el
   modelo de negocio es "equipo compartido" (aceptable) o "por asignación" (requeriría fix).
3. **Sin límite de tamaño/tipo en `subir_archivo`.** No hay validación de tamaño máximo ni de
   `tipo_archivo` (viene tal cual del cliente) antes de insertar el blob — un archivo grande o
   repetido podría inflar la tabla sin control; el content-type servido en la descarga también
   viene sin sanear del valor guardado en el upload.
4. **Duplicación de schema.** El bloque `CREATE TABLE IF NOT EXISTS` de las 3 tablas está
   copiado literal en `atencion.php` Y en `atencion_api.php` — se ejecuta en cada carga de
   página y en cada llamada AJAX. Funciona, pero es un patrón de migración embebida en el
   request-handler (mismo estilo "sin framework" que el resto de la app) que sería mejor mover a
   un script de instalación único.
5. **Errores-como-excepciones globales.** `set_error_handler` convierte cualquier `E_WARNING`/
   `E_NOTICE` en excepción capturada, devolviendo el mismo mensaje genérico que un error real.
   Bien para no filtrar información a un atacante, pero dificulta el debugging (un *undefined
   index* trivial se ve idéntico a un fallo de base de datos desde el cliente).
6. **Positivo, a diferencia de otros módulos auditados en este proyecto**: escapado consistente
   de todos los parámetros (`mysqli_real_escape_string`/`intval`), sin las inconsistencias de
   sanitización encontradas en `guardar.php` (motor de cuestionarios) o en el flujo de login/alta.

## Relación con otras secciones

- El disparador de "caso pendiente" depende de la tabla `r_salud_mental_ema` — ver
  `03-cuestionario-salud-mental.md` para el enunciado real de p45–p49 y `12-recalculo-y-scoring.md`
  para si ese "riesgo inminente" también se refleja en algún campo de puntaje calculado o es
  puramente esta consulta de 5 columnas crudas.
- El panel administrativo (`09-panel-administrativo.md`) referencia "casos detectados" — confirmar
  si usa esta misma tabla `a_atencion_casos` o una vista/lógica distinta.
