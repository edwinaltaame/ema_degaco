# 11 — Autenticación, alta de cuenta y validación institucional (DGAE)

Archivos cubiertos: `registro.php`, `alta.php` (raíz), `recupera.php`, `aviso_de_privacidad.php`,
`php/consentimiento_aviso.php`, `php/dgae.php`, `php/dgae_catalogos.php`, `php/dgae_vigencia.php`,
`php/metodos/login.php`, `php/metodos/alta.php`, `php/metodos/password.php`,
`php/metodos/delete_account.php`, `php/metodos/salir.php`, `php/metodos/codificacion.php`,
`php/apigetuser.php` (agregado en una revisión de cobertura posterior, ver apéndice al final).

## Flujo completo de alta / activación

```
1. registro.php (usuario escribe número de cuenta)
   → POST a php/metodos/alta.php (AJAX)

2. php/metodos/alta.php:
   a. Busca override activo en tabla a_override (cuenta) — mecanismo para QA/demo/registros
      forzados sin pasar por DGAE.
   b. Si no hay override: consulta el webservice institucional DGAE
      (https://unapdi.unam.mx/php/dgae/dgae_servicio.php) autenticado con
      hash('sha256', cuenta + secreto_compartido). Si DGAE no responde "El Alumno existe" → 404.
   c. Guarda/actualiza el registro en a_usuario (nombre, CURP, correo, teléfono, domicilio…)
      vía INSERT…ON DUPLICATE KEY UPDATE, y en el UPDATE fuerza `activo = 0`
      (⚠️ ver hallazgo 3 abajo).
   d. Genera un token = hash('sha256', cuenta + secreto_estático_del_código) y arma el enlace
      https://app.ema.unam.mx/alta.php?token=...
   e. Envía correo (PHPMailer, vía smtp-relay.gmail.com sin auth, "se valida por IP") con el
      enlace, al correo1 (y CC a correo2 si existe) que reportó DGAE — el usuario NO puede
      elegir el correo destino.

3. alta.php (raíz, la página del enlace del correo):
   - Busca el usuario por token (SELECT … WHERE token = ?), sin checar expiración ni "activo".
   - Formulario de nueva contraseña (reglas de frontend: ≥8 caracteres, ≥1 dígito, ≥1 símbolo).
   - POST a php/metodos/password.php → valida las mismas reglas en servidor, hashea con MD5,
     hace UPDATE contra = hash, activo = 1, token = NULL (el token sí se invalida tras un uso
     exitoso).
   - Redirige a index.php?i=1 (login).

4. index.php → login por número de cuenta + contraseña, POST a php/metodos/login.php.
```

`recupera.php` reutiliza EXACTAMENTE el mismo endpoint `php/metodos/alta.php` que el registro
inicial, solo agrega el campo oculto `recupera=1` (cambia el asunto/plantilla del correo a
"Recupera tu cuenta EMA"). No es un flujo separado: "olvidé mi contraseña" ejecuta el mismo
recorrido de "regenerar token + reactivar cuenta" que un alta nueva, con las mismas
características (y mismas debilidades) descritas abajo.

## Validación institucional (DGAE)

- `php/dgae_catalogos.php`: solo arrays estáticos PHP (sin lógica) con los catálogos que DGAE usa
  en sus respuestas: niveles (Bachillerato/Licenciatura/Maestría/Doctorado…), sistemas
  (Escolarizado/SUAyED abierta/a distancia) y ~130+ carreras con su clave numérica. Se usa para
  traducir los códigos que regresa el webservice a texto legible.
- `php/dgae_vigencia.php`: **job batch** (no vinculado a ningún flujo de usuario visible; parece
  pensado para cron/CLI) que recorre `a_usuario WHERE dgae = 0`, consulta
  `dgae_servicio_vigencia.php` por cada cuenta, y actualiza nivel/plantel/carrera/generación/
  sistema/vigencia/periodo vía SQL armado con concatenación directa de strings (no prepared
  statement) — ver hallazgo 6.
- `php/dgae.php`: **script de depuración con una cuenta real hardcodeada** (`426151182`) que
  llama al webservice DGAE y vuelca en pantalla el JSON completo (nombre, CURP, correo, teléfono,
  domicilio) — ver hallazgo 5, es el más serio de esta sección.
- La verificación de identidad real depende enteramente de que el webservice externo de DGAE
  responda `"mensaje": "El Alumno existe"` — EMA no tiene su propio padrón, es 100% dependiente de
  ese servicio (salvo por la puerta de escape de `a_override`, pensada para casos donde DGAE no
  aplica).

## Sesión tras login (`php/metodos/login.php`)

Guarda en `$_SESSION`: `id`, `nombre`, `telefono`, `correo`, `cuenta`, `privilegios`,
`plantel_asignado`. El valor de `privilegios` decide a dónde redirige tras login:

| privilegios | Redirige a | Rol |
|---|---|---|
| 0 | `usuario.php` (con parámetro si falta responder salud física/mental) | Estudiante |
| 1 | `panel.php` | Admin general |
| 2 | `atencion.php` | Personal clínico / seguimiento |
| 3 | `admin_overrides.php` | Admin de overrides |
| 4 | `panel.php` (con `plantel_asignado` acotando su vista) | Admin de entidad/plantel |
| 5 | `admin_plato.php` | Admin del módulo de nutrición |

Cada intento de login (éxito o fracaso) se inserta en `a_registro` (usuario, ip, éxito, y el
hash MD5 de la contraseña intentada en la columna `firm`).

## Consentimiento y privacidad

- `aviso_de_privacidad.php` (página completa, con `navbar.php`) contiene el aviso de privacidad
  correcto y específico de EMA (datos de salud, finalidades clínicas, domicilio de DGACO en CU).
  Este SÍ corresponde al contexto de la app.
- `php/consentimiento_aviso.php` es un partial con dos modales Bootstrap
  (`#consentimientoModal` y `#avisoprivacidad`) que se referencian desde el link "Aviso de
  Privacidad" de `index.php`/`registro.php`/`recupera.php`/`alta.php` — **pero ese link apunta a
  `data-target="#modalAvisoPrivacidad"`, un id que no existe en este partial** (el modal real se
  llama `#avisoprivacidad`, sin "modal" ni mayúsculas). No se revisó `php/navbar.php`/`php/foot.php`
  en este alcance, así que no se confirma con certeza si algún otro archivo define un elemento con
  ese id exacto — si no, el enlace simplemente no abre nada.
- Más grave: el **contenido** de ambos modales en `consentimiento_aviso.php` no habla de EMA en
  absoluto — es el aviso de privacidad y consentimiento informado de un programa distinto,
  "Acción Migrante" (`saludmental.accionmigrante.unam.mx`, correo `accion.migrante@dgaco.unam.mx`,
  menciona Moodle/Zoiper/Meet/Zoom, atención legal a personas migrantes). Todo indica que es una
  plantilla reutilizada de otro proyecto de DGACO y nunca se adaptó a EMA.
- No hay un checkbox explícito de "acepto" en el formulario de registro — el consentimiento es
  implícito ("Al hacerlo aceptas nuestro Aviso de Privacidad", como texto junto al botón Enviar),
  no una casilla que el usuario deba marcar activamente.

## Cierre de sesión y baja de cuenta

- `php/metodos/salir.php`: trivial, `session_start()` + `session_destroy()` + redirect a
  `index.php`.
- `php/metodos/delete_account.php`: requiere sesión activa, POST, y que el usuario reescriba su
  propio número de cuenta como confirmación (se compara contra `$_SESSION['cuenta']`). Borra en
  una transacción (`begin_transaction`/`commit`/`rollback`) las filas del usuario en
  `r_salud_fisica_ema`, `r_salud_mental_ema`, `a_registro`, `datos_personales` y finalmente
  `a_usuario`. Usa prepared statements en todo el borrado — es de los archivos mejor escritos de
  esta sección.

## `php/metodos/codificacion.php` — nota aparte

A pesar del nombre, **no tiene relación con tokens/IDs de autenticación**. Es un script batch que
lee las tablas catálogo `cs_salud_fisica_ema`/`cs_salud_mental_ema` y regenera la tabla
`codificacion` (diccionario de codificación de respuestas por tipo de pregunta: Abierta, Likert,
Dicotomica, Opciones/OpcionesE, OpcionesM/OpcionesME, Numero, Visual, Nula). Pertenece
temáticamente a la sección 05 (diccionario de cuestionarios), se documenta ahí con más detalle;
aquí solo se deja la aclaración porque el nombre del archivo sugiere lo contrario.

## Hallazgos de seguridad / calidad

1. **Contraseñas hasheadas con MD5 puro, sin sal** (`php/metodos/password.php`:
   `$hash = md5($passwordRaw)`; comparación idéntica en `login.php`). MD5 está roto para
   contraseñas desde hace más de una década (rainbow tables, fuerza bruta trivial con GPU). El
   propio código de `login.php` tiene un comentario reconociéndolo: *"Nota: md5 es inseguro. Se
   recomienda usar password_hash() al guardar y password_verify() al comprobar."* — quedó como
   nota, no como fix. **Es el hallazgo más importante de todo el módulo.**

2. **El token de activación/recuperación se deriva de un secreto estático hardcodeado en el
   código fuente** (`php/metodos/alta.php`: `hash('sha256', $cuenta . 'CLAVE_SECRETA_DEMO')` —
   el propio nombre de la constante sugiere que ni siquiera es el secreto de producción real,
   sino un placeholder de demo que quedó en uso). Como el número de cuenta es información
   semi-pública/adivinable (números de cuenta UNAM), cualquiera con acceso al código fuente puede
   calcular un token válido para **cualquier cuenta**, sin pasar por el correo, y usarlo en
   `alta.php?token=...` para fijar una contraseña nueva. Esto es una vulnerabilidad de
   *account takeover* completa. (Valor real de la cadena no se reproduce aquí a propósito.)

3. **Volver a registrarse (o "recuperar cuenta") desactiva la cuenta existente**
   (`ON DUPLICATE KEY UPDATE …, activo = 0` en `php/metodos/alta.php`). Combinado con el hallazgo
   2: un atacante puede desactivar la cuenta de cualquier estudiante conocido y luego activarla
   con una contraseña propia usando el token calculado — sin necesitar acceso al correo de la
   víctima en ningún momento. Cadena de ataque completa y de severidad alta.

4. **El token de activación no expira ni se invalida al generarse uno nuevo** — la única
   invalidación ocurre al usarse con éxito en `password.php` (`token = NULL`). Además, en
   `alta.php` (raíz) el bloque que debería rechazar un token inexistente está **comentado**
   (`/* if (!$row) { header('Location: index.php?error=2'); exit; } */`), así que un token
   inválido hoy probablemente produce un error fatal de PHP (acceso a índice de array nulo) en
   vez de un mensaje controlado.

5. **`php/dgae.php` es un script de depuración sin ningún control de acceso**, con un número de
   cuenta real hardcodeado (`426151182`), que consulta el webservice DGAE y **imprime en pantalla
   el JSON completo** (nombre, CURP, correo(s), teléfono(s), domicilio) de esa persona. Si esta
   ruta es alcanzable por HTTP sin autenticación —no se encontró ningún `require`/chequeo de
   sesión en el archivo— es una fuga de datos personales sensibles de un estudiante real,
   expuesta a quien conozca o adivine la URL.

6. **La clave compartida usada para autenticar contra los webservices de DGAE también está
   hardcodeada en texto plano** en tres archivos (`php/metodos/alta.php`, `php/dgae.php`,
   `php/dgae_vigencia.php}), y es una palabra corta y trivial (no se reproduce aquí, pero su baja
   entropía es evidente con solo verla). Cualquiera con el código fuente puede falsificar
   solicitudes al servicio institucional de DGAE en nombre de EMA.

7. **Sin protección contra fuerza bruta**: cada intento de login se registra en `a_registro`
   (incluyendo el MD5 de la contraseña fallida en la columna `firm`, duplicando la exposición de
   hashes débiles en una tabla de auditoría), pero no hay límite de intentos, bloqueo temporal ni
   CAPTCHA. El registro es puramente informativo, no preventivo.

8. **Sesión de 25 días** (`session.gc_maxlifetime` y cookie ambos en 2,160,000 segundos) — una
   cookie de sesión robada permanece válida casi un mes.

9. **Cuenta de prueba hardcodeada en la lógica de producción**: `login.php` tiene un caso especial
   `if ($_SESSION['cuenta'] == '306070212')` que altera el flujo de redirección post-login para
   esa cuenta puntual — típico residuo de pruebas que debería vivir en datos (tabla de overrides),
   no en código.

10. **Salida sin escapar**: `alta.php` (raíz) imprime `<?= $nombres ?>` directo desde datos que
    vienen de DGAE (o de la tabla `a_override`) sin `htmlspecialchars()` — XSS almacenado de baja
    probabilidad pero posible si algún registro de nombre contiene marcado HTML.

11. **`php/dgae_vigencia.php` arma su UPDATE por concatenación directa de strings**, no con
    prepared statements — el riesgo de inyección SQL es bajo en la práctica porque los valores
    vienen de arrays catálogo fijos (`$niveles`, `$sistemas`, etc.), pero es inconsistente con el
    resto del módulo de autenticación, que sí usa `mysqli->prepare()` en todos los demás archivos.

12. **Contraseña guardada en `localStorage` del navegador en texto plano** cuando el usuario
    marca "recordar contraseña" (confirmado también en `index.php`, documentado en el índice
    general) — se repite aquí porque `alta.php` hace lo mismo inmediatamente después de crear la
    contraseña (`localStorage.setItem('password', $p1.val())`).

13. **`php/apigetuser.php` — API pública no referenciada, con secreto y credencial de BD reales,
    no saneados.** Ver apéndice completo abajo. Es, junto con el hallazgo 2 de este documento, el
    más grave de toda la auditoría en términos de secreto expuesto en claro.

## Apéndice — `php/apigetuser.php` (encontrado en una segunda pasada de cobertura, 2026-08-20)

Este archivo **no apareció en el barrido inicial**: no lo referencia ningún otro `.php`/`.js` de
todo `ema_dgaco/html`, ni tampoco `app-dgas` ni `app-dgas-front` (se confirmó con `grep -r`
dirigido en los tres repos). Es decir, es una API completamente aislada — o la consume algún
sistema externo que no forma parte de ninguno de estos repos, o quedó huérfana. 87 líneas, sin
`session_start()`, sin `require` de `conect.php` — abre su **propia** conexión `mysqli` con su
propio usuario de base de datos.

**Qué hace**: recibe `GET ?key=...&cuenta=...`. Si `key` coincide (comparación con
`hash_equals()`, correcta contra timing attacks) con una constante `API_SECRET_KEY` definida en el
propio archivo, y `cuenta` es un número de 9 dígitos, hace un `INNER JOIN` entre `a_usuario` y
`r_salud_fisica_ema` por `cuenta` y devuelve en JSON el nombre completo y los dos correos
registrados de esa persona. CORS está abierto a cualquier origen
(`Access-Control-Allow-Origin: *`). No hay límite de tasa ni bitácora de uso.

**Por qué es grave, a diferencia del resto de credenciales ya señaladas en esta auditoría**: en
todos los demás archivos de este export, el valor de la contraseña de MySQL que aparece en el
código es un placeholder saneado en origen (`[CONTRASENA_DE_ROOT]`, ver la corrección en
`00-indice-y-arquitectura-general.md`). **Este archivo es la única excepción encontrada**: tanto
la contraseña de conexión a MySQL (usuario propio, distinto de `root`) como el valor de
`API_SECRET_KEY` están en texto plano, sin sanear, con apariencia de ser credenciales reales de
producción — no se reproducen en este documento bajo ninguna circunstancia. Quien tenga acceso a
este archivo puede, sin ninguna otra credencial, resolver nombre + ambos correos de cualquier
número de cuenta de 9 dígitos (rango enumerable), y por separado usar la contraseña de BD ahí
expuesta para lo que esa cuenta de MySQL tenga permitido.

**Recomendación**: rotar ambos secretos de inmediato (la clave de API y la contraseña de esa
cuenta de MySQL específica), y decidir si este endpoint debe seguir existiendo — si nada dentro
de este repo ni de los repos hermanos lo consume, es candidato a eliminar; si lo consume algo
externo, moverlo a un secreto real gestionado fuera del código y agregar límite de tasa.
