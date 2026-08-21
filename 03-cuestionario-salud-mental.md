# 03 — Cuestionario de Salud Mental (`salud_mental_ema`)

Fuentes: `cuestionarios/salud_mental_ema/salud_mental_ema_cuestionario.php` (generador, 24
líneas), `cuestionarios/salud_mental_ema/salud_mental_ema_condiciones.js` (branching + scoring
real, 1065 líneas), `documentacion_salud_mental.php` (documentación interna de la propia app,
776 líneas, protegida por contraseña — ver hallazgo de seguridad abajo). Cruzado contra
`app-dgas.wiki/A-‐-EMA-V1-DGACO-(Módulo-Salud-Mental).md`, ya auditada y corregida en una sesión
anterior de este proyecto a partir del HTML estático exportado (`seccionesmentalema.html`).

**Importante sobre el método**: el análisis anterior (sesión previa + el trabajo de autofill de
esta misma sesión) se hizo sobre un *export estático* del HTML, donde todas las preguntas
aparecían visualmente en orden `p1…p228`. Ese export **no contenía** `salud_mental_ema_condiciones.js`
cargado/funcional, así que el orden real de navegación y toda la lógica de puntuación eran
invisibles. Este documento cubre exactamente esas dos piezas que faltaban.

## Qué es

Generador estándar del motor de cuestionarios (ver `01-motor-cuestionarios.md`) instanciado con:
- Tabla: `cs_salud_mental_ema`, 228 preguntas (`$num_preguntas = 228`).
- Resultado: `r_salud_mental_ema`.
- Instrumentos combinados en un solo flujo secuencial-condicional (`$id_inputs`): exposición a
  trauma, PCL-5, GAD (ansiedad), PHQ (depresión), riesgo suicida, ASSIST (11 sustancias +
  inyectada), TDAH, oposicionista desafiante, trastorno alimentario (SCOFF), tratamiento previo,
  apoyo social percibido.
- Páginas de instrucción (`$ids_instrucciones` / `$indices_instrucciones`): `EMA_salud_mental`(0),
  `EMA_violencia`(1), `EMA_PCL5`(17), `EMA_assist`(50), `EMA_TDAH`(152), `EMA_TDAH2`(154 — una
  segunda instrucción **dentro** de la sección TDAH, entre el bloque infantil y el de impacto en
  adulto; no documentada en `documentacion_salud_mental.php`), `EMA_apoyo`(213).

## Mapeo pregunta → instrumento (rangos reales, confirmados en código)

| Instrumento | Preguntas | Notas |
|---|---|---|
| Exposición a trauma/adversidad | p1–p16 | 16 ítems Sí/No; puntaje = suma(p1-16) **+ p146** |
| COVID-19 (ítem suelto) | p146 | Ver orden real de navegación abajo — **no** va después de p145 en el flujo |
| PCL-5 (estrés postraumático) | p17–p26 | 8 ítems de tamizaje (p17-24) + p25 (duración) + p26 (interferencia) |
| GAD (ansiedad) | p27–p34 | GAD-2 screener p27-28; escala completa suma p27-p33 (7 ítems); p34 = interferencia |
| PHQ (depresión) | p35–p44 | PHQ-2 screener p35-36; escala completa suma p35-p43 (9 ítems); p44 = interferencia |
| Riesgo suicida | p45–p49 | 5 ítems, severidad estrictamente jerárquica (ver abajo) |
| ASSIST (por sustancia) | p50 (selector) + bloques por sustancia | Tabaco p51-60, **Vapeadores p61-67**, Alcohol p68-80, Cannabis p81-88, Cocaína p89-96, Estimulantes p97-104, Inhalantes p105-112, Sedantes p113-120, Alucinógenos p121-128, Opiáceos p129-136, Otra sustancia p137-144 |
| Uso inyectado | p147–p149 | Alcanzable también saltando directo desde p144 |
| `p145` | — | Confirmado (igual que en el análisis de HTML): **div vacío, sin campo real ni lógica**, no aparece ni una vez en `condiciones.js` |
| TDAH | p152–p178 | Infantil p152-173 (11+11 ítems), gate adulto p174, impacto adulto p175-178 |
| Oposicionista desafiante (TOD) | p179–p192 | Síntomas p180-190 (11 ítems), impacto p191, síntomas actuales p192 |
| Alimentación (SCOFF ampliado) | p193–p197 | 5 ítems + subtipificación (bulimia/anorexia/atracón) |
| Tratamiento (histórico + actual) | p198–p212 | Sin lógica de puntuación, solo branching |
| Apoyo social percibido | p213–p224 | 12 ítems, promedio (no suma) |
| Búsqueda de ayuda / apoyo UNAM | p225–p228 | p225 es gate: si 0, termina el cuestionario ahí |

Esto coincide con lo ya documentado en la wiki corregida. La wiki **no documenta fórmulas de
puntuación ni cutoffs clínicos en absoluto** (correcto — esa información no existe en el HTML, solo
en este JS) — todo lo que sigue es información nueva que ningún documento previo del proyecto
cubría.

## Orden real de navegación (branching) — hallazgo relevante

El orden de las preguntas en el DOM (`p1, p2, p3...`) **no es el orden real de navegación**. La
función `$("#sigue").click(...)` decide el siguiente `#siguiente` dinámicamente:

- Tras `p16` (última pregunta de exposición a trauma), el flujo **salta directo a `p146`
  (COVID)** — antes de PCL-5, no después de la sección de sustancias como su posición en el DOM
  sugeriría.
- En `p146`: si `suma(p1-p15) == 0 AND p146 == 0` (ningún trauma reportado, incluido COVID),
  salta directo a `p27` (sección de ansiedad), **saltándose PCL-5 por completo**. En cualquier
  otro caso continúa a `p17` (PCL-5).
- Saltos de sección estándar por puntaje bajo en el screener: PCL-5 (`f(17,24) < 15` → salta a
  p27), GAD-2 (`f(27,28) < 3` → salta a p35), PHQ-2 (`f(35,36) < 3` → salta a p45), suicidio
  (`f(45,48) == 0` → salta a p50).
- ASSIST: `siguiente_assist(sustancia)` es una función recorredora que, sustancia por sustancia,
  revisa si el usuario marcó esa sustancia en `p50` (checkbox `g_o(50, índice)`) y si no, salta a
  la siguiente sustancia en la lista `["tabaco","vapeadores","alcohol","cannabis","cocaina",
  "estimulantes","inhalantes","sedantes","alucinogenos","opiaceos","otra_sustancia","inyectada"]`.
  Dentro de cada sustancia hay además 2 saltos más finos (pregunta "1.2 = No" y pregunta "2 =
  Nunca" saltan a la pregunta 6 de esa subsustancia).
- TDAH: gate en p153 (si ni p152 ni p153 = 1, salta a p179/TOD). Tras completar el bloque
  infantil (p162), si `tdah1 >= 6` (6+ de 11 ítems ≥3) continúa a p174 (gate adulto), si no salta
  directo a p179 (TOD). Si p174 = 0 (sin síntomas actuales), también salta a p179.
- TOD: gate en p179; tras el bloque de síntomas (p190), si `oposicionista2 < 4` (menos de 4 de 11
  ítems ≥3) salta a p193 (alimentación); si `p191 < 2` (impacto bajo) también salta a p193.
- Tratamiento: gate p198; `p202=0` salta a p204; `p204=1` salta a p206; en p206 si no marcó la
  opción "medicamento" salta a p208.
- Fin: en p225, si = 0 termina el cuestionario ahí mismo (`$('#fin').show()`); si no, continúa
  hasta p228 y termina igual.

## Puntuación y cutoffs clínicos (toda esta sección es información nueva — no estaba en la wiki)

Funciones auxiliares usadas (definidas en el motor genérico, no en este archivo — ver
`01-motor-cuestionarios.md`): `g(n)` = valor de `pn`; `f(a,b)` = suma de `pa` a `pb`; `g_o(n,i)`
= valor/estado de la opción `i` del checkbox múltiple de `pn`.

| Instrumento | Fórmula real | Cutoffs reales |
|---|---|---|
| Exposición | `f(1,16) + g(146)` | Sin cutoff propio — solo alimenta gravedad si PCL-5 se dispara |
| PCL-5 | `f(17,26)` (screening: `f(17,24)`) | `g(25)==1 & g(26)<=3` → estrés agudo (leve); `g(25)==1 & g(26)>3` → estrés agudo probable (**gravedad 1**); `g(25)==2 & g(26)<=3` → no especificado (gravedad 1); `g(25)==2 & g(26)>3` → **TEPT probable, gravedad 2** |
| Ansiedad (GAD) | `f(27,33)` — **7 ítems, incluye el screener p27-28** | 3–9 leve (grav.1); 10–13 con `p34<3` moderada (grav.2); `>=14` **o** (`>9` con `p34>2`) marcada (grav.3) |
| Depresión (PHQ) | `f(35,43)` — **9 ítems, incluye el screener p35-36** | Mismos cortes que ansiedad, usando `p44` como ítem de interferencia |
| Suicidio | items p45,p46 (ideación), p47 (plan), p48 (intento previo), p49 (riesgo inminente) | Ninguno (grav.0); bajo: (`p45` o `p46`)=1 y `p47=p48=p49=0` (grav.1); moderado: + `p48=1` (grav.2); alto: `p47=1 & p48=0 & p49=0` (grav.3); muy alto: `p47=1 & p48=1 & p49=0` (grav.3); **inminente: `p49==1` — por sí solo, sin importar p45-48 — (grav.4, la única vía a gravedad 4 de todo el cuestionario)**. También calcula `antecedente_suicida` = `f(45,47)==0 & p48==1 & p49==0` |
| ASSIST (c/u sustancia) | suma de ítems propios de esa sustancia | 0–10 sin intervención (0–3 para **tabaco**, cutoff distinto); 11–26 intervención breve (grav.2); >26 intensiva (grav.3). **Vapeadores no tiene score ni cutoff — el código tiene comentarios `//¿debe dar retro de nivel de riesgo?` sin resolver, ver hallazgos** |
| Inyectada | `f(148,149)` | Solo evalúa si `g(147)==2`: `==0` intervención breve (grav.2), `>=1` intensiva (grav.3) |
| TDAH | conteos `tdah1`(p152-162≥3), `tdah2`(p163-173≥3), `tdah3`(p175-178≥3) | Clasifica infantil (inatento/hiperactivo/combinado) por `tdah1`/`tdah2` ≥6 de 11; si además `p174==1`, subclasifica adulto con/sin impacto funcional según `tdah3` ≥2 de 4 — **con impacto → gravedad 2** |
| TOD | conteo `oposicionista2` (p180-190≥3) | `>=4` de 11 → posibles síntomas; + `p191>=2` (impacto) + `p192==1` (síntomas actuales) → **gravedad 2** |
| Alimentación (SCOFF+) | `f(193,197)` | **`>=2` → tamizaje positivo, gravedad 2** (no "≥3" — ver discrepancia). Subtipos por patrón exacto: bulimia (`193=1,194=1,195=0,196=0`), anorexia restrictiva (`193=0,194=1,195=1,196=1`), anorexia purgativa (`193=1,194=1,195=1,196=1`), atracón (`193=0,194=1,195=0,196=0,197=1`), resto → "no especificado" |
| Apoyo social | `f(213,224) / 12.0` (promedio, **sin ajuste adicional**) | Escala invertida (1=máximo acuerdo=máximo apoyo): `[1,3)` alto apoyo (grav.1, sin flag `apoyo_social`); `[3,5]` medio (grav.2, `apoyo_social=1`); `>5` bajo (grav.3, `apoyo_social=1`) |

**Retroalimentación final** (`retros = ["EMA_prevencion","EMA_leve","EMA_moderado","EMA_grave","EMA_especial"]`):
se conserva siempre el nivel de gravedad más alto detectado en cualquier sección
(`gravedad_retro` = max de `gravedad_1..4`). **`EMA_especial` (nivel 4, "Riesgo inminente de
suicidio - Atención inmediata") es alcanzable única y exclusivamente por `p49==1`** — ningún otro
instrumento puede empujar al usuario a ese nivel.

## Discrepancias encontradas — código real vs. `documentacion_salud_mental.php`

`documentacion_salud_mental.php` es la documentación interna oficial de la propia app (no la
wiki). Se comparó pregunta por pregunta y **contiene varios errores reales frente al código que
realmente se ejecuta**:

1. **Ansiedad y depresión — fórmula de puntaje mal transcrita**: el doc dice "Puntuación
   ansiedad: suma(p29 a p33)" y "Puntuación depresión: suma(p37 a p43)" — **excluyendo** los
   ítems del screener (p27-28 y p35-36) de la suma total. El código real los incluye:
   `f(27,33)` y `f(35,43)`. El doc subestima el puntaje real en ambos casos.
2. **Apoyo social — fórmula Y polaridad de los cutoffs equivocadas**: el doc dice
   `(suma(p213-224)/12) - 1` (resta 1 que no existe en el código: es solo `f(213,224)/12.0`) y
   además **etiqueta los cutoffs al revés**: el doc llama "Alto" a los promedios ≥6 y "Bajo" a
   2-3.9, cuando el código real hace exactamente lo opuesto (promedio bajo = alto apoyo
   percibido, porque la escala está invertida: 1 = "muy de acuerdo"). Es el hallazgo más serio de
   esta comparación porque invierte el sentido clínico del resultado.
3. **Trastorno de alimentación — condiciones incompletas y cutoff distinto**: el doc omite la
   condición sobre `p194` en anorexia restrictiva/purgativa, omite `p195`/`p196` en bulimia, no
   menciona el subtipo "trastorno por atracón" en absoluto, y da el cutoff general como "suma ≥
   3" cuando el código usa `>= 2`.
4. **Riesgo suicida — "criterio de Panel de Atención" no corresponde al código de este archivo**:
   el doc agrega una nota "Criterio de Riesgo Inminente (Panel de Atención): p45=1 AND p46=1 AND
   p47=1 AND p48=1 AND p49=1" (los 5 ítems en 1) que **no existe en esta lógica** — aquí
   `p49==1` por sí solo ya es gravedad 4/riesgo inminente. Puede ser un criterio real usado en
   otro lugar (`atencion.php`/`recalcular_salud_mental.php`, fuera del alcance de este documento
   — ver `10-atencion-clinica.md` y `12-recalculo-y-scoring.md`) mal transcrito aquí, o
   directamente incorrecto; no se pudo confirmar sin leer esos archivos.
5. **PCL-5 — error menor de rango**: el doc dice el screener es "suma(p16-p24) < 15" (incluye
   p16, que pertenece a la sección anterior); el código real es `f(17,24) < 15`.
6. Nada de esto entra en conflicto con la wiki de `app-dgas.wiki`, porque la wiki nunca documentó
   fórmulas de puntuación — es información puramente nueva de esta auditoría.

## Hallazgos de seguridad/calidad

- **Acceso a `documentacion_salud_mental.php` protegido por un secreto trivial**: el archivo
  compara `$_GET['key']` contra un hash MD5, y el propio código lo declara en un comentario:
  `// Hash MD5 de "ema"`. La "contraseña" del panel de documentación interna es literalmente el
  nombre de la aplicación. Cualquiera con acceso al código fuente (o que simplemente lo adivine)
  puede leer esta documentación interna sin autenticarse de verdad. Riesgo bajo en sí mismo (es
  solo documentación, no datos de pacientes) pero es un patrón de "seguridad por oscuridad" muy
  débil que vale la pena señalar.
- **Posible integridad del lado del cliente sin recomputar en servidor**: toda la puntuación
  (incluida la clasificación de riesgo de suicidio) se calcula en JavaScript en el navegador y se
  deposita en campos ocultos (`#puntuacion`, `#puntuacion_retro`, `#retro_final`,
  `#retroalimentacion_salud_mental_ema`) que presumiblemente se envían tal cual a
  `cuestionarios/guardar.php` al hacer submit. **No se confirmó en este documento** si el
  servidor recalcula/valida estos valores o los persiste directamente como los recibe — si es lo
  segundo, un usuario podría alterar su propia clasificación de riesgo (incluida la de riesgo
  suicida inminente) manipulando el DOM/POST antes de enviar. Esto debe verificarse en
  `01-motor-cuestionarios.md` (`guardar.php`) y/o `12-recalculo-y-scoring.md`.
- **Funcionalidad de "vapeadores" incompleta en producción**: el bloque de vapeadores (p61-67)
  se navega y guarda como los demás, pero no tiene score ni cutoff — los comentarios del propio
  código (`//¿debe dar retro de nivel de riesgo?`) muestran que quedó sin terminar. No genera
  ningún error, pero el usuario nunca recibe retroalimentación de riesgo por vapeo aunque
  responda afirmativamente.
- Duplicación de lógica de puntuación en dos lenguajes (JS aquí, presumiblemente PHP también en
  `recalcular_salud_mental.php` para recálculos por panel) es un riesgo de divergencia futura —
  si se corrige un cutoff en un lado y no en el otro, los resultados en vivo y los recalculados
  después divergirían silenciosamente. Verificar en `12-recalculo-y-scoring.md`.
