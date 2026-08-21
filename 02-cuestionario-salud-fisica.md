# Módulo Salud Física (`salud_fisica_ema`)

Fuentes: `cuestionarios/salud_fisica_ema/salud_fisica_ema_cuestionario.php` (config, 24 líneas),
`cuestionarios/salud_fisica_ema/salud_fisica_ema_condiciones.js` (branching real, 153 líneas),
`documentacion_salud_fisica.php` (doc interna de la propia app, 613 líneas). Contrastado contra
`app-dgas.wiki/A-‐-EMA-V1-DGACO-(Módulo-Salud-Física).md` (auditada en sesión previa de este
proyecto contra el HTML exportado, no contra este código fuente).

## Configuración del módulo

`salud_fisica_ema_cuestionario.php` es solo un archivo de parámetros que se incluye dentro del
motor genérico (`cuestionarios/cuestionario.php`, documentado en `01-motor-cuestionarios.md`):

- Tabla de definición de preguntas: `cs_salud_fisica_ema`.
- Tabla de resultados: `r_salud_fisica_ema`.
- 127 preguntas (`p1`-`p127`, con `p27` inexistente — ver más abajo).
- Un solo bloque de instrucciones inicial (`EMA_general`).
- **Bug menor encontrado**: la variable `$titulo` de este archivo dice literalmente
  `"salud_mental_ema"` en vez de `"salud_fisica_ema"` (línea 4 de
  `salud_fisica_ema_cuestionario.php`) — copy-paste no corregido. Impacto probable: bajo (esta
  variable no se usó en ningún otro lugar visible de este archivo ni de `condiciones.js`), pero
  vale la pena verificar en `01-motor-cuestionarios.md` si el motor genérico la usa para algo
  visible al usuario (p. ej. un `<title>` o encabezado).

## Estructura por secciones ("cédulas")

La propia app organiza el cuestionario en 3 "cédulas" (agrupaciones temáticas con su propio color
en la doc interna), confirmadas 1:1 entre `documentacion_salud_fisica.php` y `condiciones.js`:

| Cédula | Preguntas | Contenido |
|---|---|---|
| Lila | p1–p81 | Datos generales/antecedentes, menstruación (solo mujeres), salud sexual, salud visual, peso/nutrición, apoyo familiar, actividad física |
| Naranja | p82–p87 | Ejercicio |
| Café | p88–p127 | Salud dental |

El detalle pregunta-por-pregunta (enunciado exacto, tipo de campo, opciones) ya está bien cubierto
en `app-dgas.wiki` — no se repite aquí. Esta sección se enfoca en lo que la wiki **no** cubre: la
lógica real de branching/paginación.

## Lógica de branching (nueva, no estaba en la wiki)

`condiciones.js` corre en el evento `click` del botón `#sigue` y decide a qué pregunta saltar
(`$("#siguiente").val(N)`) antes de avanzar. Usa dos helpers no definidos en este archivo (deben
vivir en el motor genérico, ver `01-motor-cuestionarios.md`): `g(n)` = valor de la pregunta `n`, y
`f(a,b)` = suma/OR de valores en el rango `a..b`.

| En pregunta | Condición | Salta a | Efecto |
|---|---|---|---|
| p12 | `g(1) != 2` (sexo biológico ≠ Mujer) | p15 | Omite menstruación (p13-p14) para quien no es mujer |
| p15 | `g(15) == 0` (nunca ha tenido relaciones sexuales) | p23 | Omite toda la subsección de salud sexual (p16-p22) |
| p18 | `g(1) != 2` (no es mujer) | p20 | Omite pregunta de métodos anticonceptivos femeninos |
| p20 | `g(20) == 0` (nunca ha tenido ETS) | p22 | Omite tratamiento recibido por ETS |
| p23 | `g(23) == 1` (ve bien sin lentes) | p28 | Omite el resto de salud visual completo, incluyendo p24 |
| p24 | `g(24) == 1` (usa lentes recetados) | p28 | Igual que arriba — cualquiera de las dos "Sí" evita el Snellen |
| p26 | siempre | p28 | p27 no existe (hueco intencional, ya documentado en la wiki) |
| p29 | `g(29) == 0` (no ha bajado de peso) | p32 | Omite subsección de pérdida de peso intencionada/no intencionada |
| p45 | `g(40) == 0` (ningún padre vivo) | p47 | Omite 1 pregunta sobre apoyo de los padres (p46) |
| **p75** | **siempre, sin condición** | **p78** | **p76 y p77 nunca se muestran a nadie — ver hallazgo abajo** |
| p82 | `g(82) == 0` (no hace ejercicio) | p86 | Omite tipo/frecuencia/duración de ejercicio (p83-p85) |
| p88 | `g(88) == 0` (no ha recibido atención dental) | p90 | Omite motivos de atención (p89) |
| p97 | `f(90,97) == 0` (sin ninguna molestia dental) | p99 | Omite si acudió al dentista por esas molestias (p98) |
| p103 | `g(103) == 0` (no le faltan dientes) | p105 | Omite causas de pérdida (p104) |
| p109 | `g(109) == 0` (no usa cepillo) | p115 | Omite tipo de cerdas/moja el cepillo/frecuencia de cambio/veces al día/duración (p110-p114) |
| p127 | siempre (última pregunta) | `400` (fin de cuestionario) | Muestra `#fin` |

### Hallazgo: p76 y p77 son preguntas muertas

El salto `if (act == 75) { $("#siguiente").val("78"); }` no tiene ninguna condición — se ejecuta
**siempre**, para cualquier usuario. El comentario del propio código lo confirma:
`//omitir pregunta repetida sobre ejercicio y pregunta sobre baile`. Esto significa que **p76**
("¿Cuántas horas a la semana dedicas a deporte o ejercicio?") y **p77** ("¿...a bailar?") — que sí
existen como preguntas completas en `cs_salud_fisica_ema` y en el HTML renderizado — **nunca se le
muestran a ningún usuario en producción**. No es un bug de esta auditoría: es una decisión de
producto ya tomada por el equipo original (probablemente porque p76 duplicaba la pregunta p85
"¿Cuántas horas a la semana dedicas a hacer ejercicio?" del bloque de Ejercicio), simplemente
nunca se limpiaron las preguntas del catálogo ni de la base. Relevante para quien vaya a analizar
los datos de `r_salud_fisica_ema`: las columnas `p76`/`p77` van a existir pero estar siempre
vacías/nulas.

## Puntuación / retroalimentación — no existe

A diferencia de lo que hicimos en `app-dgas` para Tamizaje de Dismenorrea, este módulo **no
calcula ninguna alerta clínica ni score de riesgo**. Al final del flujo, `condiciones.js` solo:

1. Calcula IMC: `IMC = g(4) / ((g(5)/100)^2)` (peso en kg / estatura en m al cuadrado).
2. Arma una cadena de texto descriptiva en `puntuacion_retro` con: qué antecedentes familiares se
   marcaron en p9 (artritis/cáncer/enfermedades del corazón/depresión/diabetes/ansiedad/
   obesidad/presión alta/VIH), el IMC con 3 decimales, y dos flags binarios de texto
   (`Peso bajo: 1/0` si IMC < 18.5, `Sobrepeso: 1/0` si IMC ≥ 25).
3. `retroalimentacion_salud_fisica_ema` queda como un solo espacio en blanco `" "` — no hay
   mensaje real de retroalimentación para el usuario en este módulo (el bloque `//resultados` del
   código está completamente vacío).

Esto coincide exactamente con lo que dice `documentacion_salud_fisica.php` ("El cuestionario de
salud física no genera una retroalimentación automática como el de salud mental"), así que no es
una discrepancia — es comportamiento documentado y confirmado en el código real.

## Discrepancias encontradas

| Fuente | vs. código real | Resultado |
|---|---|---|
| `documentacion_salud_fisica.php` | Branching, cédulas, fórmula de IMC, ausencia de retroalimentación | **Coincide exactamente**, línea por línea. Es documentación confiable y al día. |
| `app-dgas.wiki` (Módulo Salud Física) | Contenido pregunta-por-pregunta (enunciados, tipos, opciones) | Ya auditado y confirmado correcto en sesión previa (2026-08-19), contra el HTML — se mantiene válido. |
| `app-dgas.wiki` (Módulo Salud Física) | Lógica de branching/saltos entre preguntas | **Ausente casi por completo** — solo documenta el hueco de p27; no menciona ninguno de los 15 saltos condicionales de la tabla de arriba, ni el hallazgo de p76/p77 muertas. La auditoría previa fue explícitamente solo de contenido ("ignora lo que se refiere a Laravel"), así que esto no es un error de esa auditoría, es un alcance que quedó fuera. Recomendación: si se quiere una wiki completa del comportamiento, vale la pena agregar esta tabla de branching allá también. |

## Hallazgos de seguridad/calidad

- **`documentacion_salud_fisica.php` tiene "protección" trivial**: compara `$_GET['key']` contra
  un hash hardcodeado en texto plano en el propio archivo — y el comentario en la línea 2 del
  archivo literalmente dice `// Hash MD5 de "ema" = 4578692b5e8f4d4edbc920c7d36c6901`. Es decir,
  la contraseña de acceso a esta documentación interna es la palabra `ema`, publicada en claro en
  el propio código fuente. No protege nada realmente — cualquiera con acceso al código (o que
  adivine la password obvia) puede leer esta documentación. No expone PII de usuarios reales, pero
  sí expone la arquitectura de negocio del cuestionario. Ver consolidado en
  `18-seguridad-y-notas.md`.
- Bug cosmético de copy-paste (`$titulo` con el nombre del módulo equivocado) — ver arriba, impacto
  bajo pero fácil de corregir.
- Ninguna llamada a `htmlspecialchars`/escape visible en este archivo (no aplica directamente aquí
  ya que este archivo es config, no output — se revisará en el motor genérico).
