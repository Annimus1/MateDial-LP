# Brief de rediseño visual — MateDial

## 1. Objetivo

Rediseñar la landing de MateDial tomando como **referencia de categoría** a Enzo Dialer (dialer outbound para real estate), pero con una identidad y arquitectura propias que no puedan leerse como plagio, rebrand ni copia de trade dress.

Resultado esperado: un set de imágenes generadas con Nano Banana (Gemini) o similar para evaluar direcciones visuales antes de tocar código.

## 2. Reglas de oro (qué NO copiar de Enzo)

| Área | Regla |
| --- | --- |
| Copy | No reutilizar frases, titulares, bullets ni estructura de párrafos de Enzo. La copy se escribe nueva. |
| Testimonios | Prohibido reutilizar nombres, citas, iniciales o casos de Enzo (Rawnie T., Noemie L., Eric Delgado, Luxury Collective, etc.). Deben ser historias propias, verificables o anonimizadas. |
| Datos | No copiar el caso 400 → 800 deals / 2x ni el layout de "success story" de Enzo. |
| Mockups | No replicar el panel de "LIVE SESSION / LINES · 1 AGENT" con las mismas filas y estados ("Ringing…", "Voicemail detected — skipped"). |
| Secciones | No repetir el orden exacto de Enzo: Hero → Trust → 4 métricas → 6 features cards → quotes → case study → 3 videos → CTA → footer. |
| Nombres de terceros | No mencionar integraciones (Follow Up Boss, GoHighLevel, etc.) salvo que MateDial las tenga confirmadas. |

Sí se puede compartir: categoría, paleta de marca propia, tono directo "operator-to-operator", foco en real estate, y conceptos funcionales (pacing, caller ID rotation, CRM sync).

## 3. Dirección creativa propuesta: **"The Signal Room"**

Enzo vende "más conversaciones, misma lista" con una estética SaaS clara y limpia. MateDial se diferencia con una estética de **sala de control operativa**:

- **Concepto:** el piso de llamadas como instrumento de precisión. Señal vs. ruido, número sano vs. número quemado.
- **Sensación:** cálida, editorial, con textura de papel/risograph + UI oscura de consola. Menos "startup azul", más "cuarto de operaciones".
- **Contraste con Enzo:** Enzo es blanco, azul y tarjetas planas; MateDial usa lienzo warm `#FDF7F2`, tinta `#1E293B`, bloques `#0052B4` profundos, acento `#E65C2E` y un motivo gráfico propio: **ondas de señal / líneas de pulso**.
- **Motivo gráfico:** una retícula de "pulse lines" (líneas horizontales que se interrumpen cuando un número cae o se contesta). Nada de blobs genéricos.

### Tokens permitidos

| Token | Valor | Uso |
| --- | --- | --- |
| `--color-brand-primary` | `#0052B4` | consola, bloques oscuros, datos |
| `--color-brand-accent` | `#E65C2E` | señal, CTA, highlights |
| `--color-brand-ink` | `#1E293B` | tipografía principal |
| `--color-brand-canvas` | `#FDF7F2` | fondo cálido |
| `--bg-surface` | `#FFFFFF` | tarjetas |
| `--accent-blue-soft` | `#D3E3FD` | fondos suaves |
| `--accent-orange-soft` | `#FCE4D8` | fondos suaves |

Tipografía sugerida: display condensada/geométrica pesada para titulares (sin la misma fuente que Enzo) + sans legible para cuerpo. No usar iconos genéricos de librería repetidos en las 6 cards.

## 4. Mapa de secciones: qué se queda, qué cambia y qué es nuevo

Orden propuesto (distinto al de Enzo):

1. **Hero** → modificar
2. **Trust strip** → modificar
3. **SeatLedger** → rediseñar como "Shift Ledger"
4. **¿Qué pasa en un turno?** → **NUEVA** (timeline Before / During / After)
5. **PlatformBento** → rediseñar con bento asimétrico
6. **Number Health Console** → **NUEVA** (visualización de rotación de números)
7. **FloorQuotesMarquee** → rediseñar como "Field Notes"
8. **SuccessStoryBanner** → reemplazar caso y layout
9. **VideoProofGrid** → rediseñar como "Recordings"
10. **DiscoveryCloser** → rediseñar
11. **Footer** → rediseñar

### Detalle por sección

#### 4.1 Hero — modificar
- **Qué evitar:** split copy + panel "LIVE SESSION" a la derecha con filas de líneas y estados. Es el layout más reconocible de Enzo.
- **Propuesta:** composición editorial asimétrica: titular a la izquierda en 3 líneas con una palabra en acento; a la derecha una **imagen full-bleed recortada tipo polaroid/consola** (foto real de piso + overlay de pulso). Sin panel de líneas.
- **Nuevo microcopy:** enfocado en control y números propios.
- **CTA primario:** mantener "Schedule a discovery call" (es el CTA de marca, no de Enzo).
- **Entregable imagen:** variantes A / B / C (ver prompts 5.1).

#### 4.2 Trust strip — modificar
- **Qué evitar:** marquee infinito de logos genéricos y el texto "Trusted by agents and teams at".
- **Propuesta:** cinta estática de 3–4 "signals" con tipografía mono/uppercase y separadores de pulso; si hay logos reales, mostrarlos en blanco/negro sobre `#1E293B`.
- **Entregable:** textura/patrón de fondo opcional (prompt 5.2) o set de iconos de señal.

#### 4.3 SeatLedger — rediseñar como "Shift Ledger"
- **Qué evitar:** las 4 tarjetas de métricas con números gigantes (`14`, `100`, `<3%`, `$0`) y labels uppercase alineadas igual que Enzo.
- **Propuesta:** una **tabla/ledger horizontal** tipo estado de cuenta operativo: filas con label, valor, delta y mini-visualización. En mobile se apila como fichas. Fondo `#1E293B` o tarjeta clara con borde punteado. Sin las mismas 4 métricas ni los mismos labels.
- **Entregable:** ilustración/iconografía de ledger (prompt 5.3), no captura de UI.

#### 4.4 NUEVA: "One shift, three acts" (timeline)
- **Objetivo:** mostrar cómo se vive MateDial en un turno: **Before** (importar lista, reglas de campaña) → **During** (pacing, rotación, whisper) → **After** (disposiciones, sync, reporte).
- **Layout:** 3 columnas con línea de tiempo horizontal; una imagen/ilustración por acto; números de paso en acento; tarjetas sin bordes redondeados gigantes (usar esquinas 12–16px).
- **Por qué diferencia:** Enzo no tiene timeline de turno; comunica features, no operación.
- **Entregable:** 3 imágenes cohesivas (prompt 5.4).

#### 4.5 PlatformBento — rediseñar
- **Qué evitar:** grid de 6 tarjetas iguales en 2 columnas con número `01–06` y tags ("Power / Preview / Predictive").
- **Propuesta:** bento asimétrico de 5–6 bloques de distinto tamaño (2 grandes, 2 medianas, 2 chicas), cada uno con una **ilustración propia** y copy nueva. Un bloque puede ser interactivo/simulado (p. ej. "pacing dial" con slider estático en CSS).
- **Entregable:** set de ilustraciones en un mismo estilo (prompt 5.5), 3 direcciones para elegir.

#### 4.6 NUEVA: "Number Health Console"
- **Objetivo:** visualizar rotación y salud de números (el diferenciador real de MateDial: registro en Verizon/T-Mobile + rotación).
- **Layout:** mockup de consola en tarjeta oscura `#0052B4`/`#1E293B` con un gráfico de pulso, lista de números con estado (healthy / warming / resting) y un gauge de "spam risk". La UI puede construirse en HTML/CSS; la imagen generada es solo inspiración/hero.
- **Entregable:** 2 variantes de consola (prompt 5.6).

#### 4.7 FloorQuotesMarquee — rediseñar como "Field Notes"
- **Qué evitar:** marquee infinito de citas y el heading `"IN THEIR WORDS / STRAIGHT FROM THE FLOOR."`.
- **Propuesta:** grilla editorial tipo "field notes": 3–5 tarjetas con cita corta, rol y ciudad; sin fotos de personas reales (usar iniciales o retratos generados ficticios si se decide). Fondo `#FDF7F2` con textura de papel.
- **Entregable:** estilo de tarjeta + retratos ficticios opcionales (prompt 5.7). Las citas deben ser propias.

#### 4.8 SuccessStoryBanner — reemplazar
- **Qué evitar:** caso Luxury Collective / Eric Delgado / 2x / 400→800 / layout de banner oscuro con número gigante de fondo.
- **Propuesta:** formato "Case file" horizontal: ficha de caso con 3 datos propios, cita corta, y una imagen editorial (oficina/piso, sin marca). Fondo `#FFFFFF` con borde `#1E293B` y una esquina en acento. Datos y personas deben ser reales o claramente marcados como escenario.
- **Entregable:** imagen editorial (prompt 5.8).

#### 4.9 VideoProofGrid — rediseñar como "Recordings"
- **Qué evitar:** 3 tarjetas "VIDEO TESTIMONIAL" con títulos genéricos de Enzo.
- **Propuesta:** galería tipo "tape deck": thumbnails 16:9 con overlay de duración y play; títulos propios; si no hay videos, mostrar estado "coming soon" diseñado (no caja vacía).
- **Entregable:** 3 thumbnails (prompt 5.9).

#### 4.10 DiscoveryCloser — rediseñar
- **Qué evitar:** el bloque "SEE IT RUN ON YOUR OWN LIST" con los 4 bullets calcados de Enzo.
- **Propuesta:** panel tipo "boarding pass" o "call sheet" con: duración, formato, disponibilidad y 3 bullets propios; una imagen/ilustración de fondo lateral. CTA grande.
- **Entregable:** fondo/ilustración (prompt 5.10).

#### 4.11 Footer — rediseñar
- **Qué evitar:** mismas columnas Resources/Company y estructura de Enzo.
- **Propuesta:** footer con wordmark gigante recortado, 2 columnas de navegación, bloque de contacto y línea de estado tipo "system status". Fondo `#1E293B`.

## 5. Prompts listos para Nano Banana / Gemini / Midjourney

### Cómo usarlos
- Copia el prompt completo (está en inglés a propósito: los modelos de imagen responden mejor).
- Pide siempre **sin texto, sin logos, sin watermarks**; el texto real se renderiza en HTML.
- Genera 3 variantes por asset y guárdalas con la nomenclatura: `matedial-<seccion>-<variante>-<version>.png`.
- Relaciones de aspecto: hero 4:5 o 1:1; secciones 16:9 o 3:2; thumbnails 16:9; retratos 1:1.
- Revisa coherencia de paleta entre assets (mismos colores, misma luz, mismo grano).

### Prompt global negativo (añadir al final de todos)
```
negative: text, letters, numbers, watermark, logo, brand name, UI labels,
cluttered background, generic corporate stock photo, glossy 3D render,
neon cyberpunk, purple gradients, heavy vignette, distorted hands,
extra fingers, low resolution, jpeg artifacts
```

### 5.1 Hero — 3 variantes

**Variante A — "Signal Room" (fotografía editorial + overlay de pulso, 4:5)**
```
Editorial photograph of a modern real-estate call floor at dusk, shot from a
slightly elevated side angle. Three agents in focus at their desks, headsets on,
soft warm window light, deep navy shadows, warm cream and terracotta accents.
Over the image, subtle abstract horizontal pulse lines in bright orange (#E65C2E)
that break and reconnect like a call signal. Shallow depth of field, 35mm lens,
natural film grain, calm confident mood, color palette: warm cream #FDF7F2,
deep ink #1E293B, cobalt blue #0052B4, terracotta orange #E65C2E.
No text, no logos, no screens with readable UI. Aspect ratio 4:5.
```

**Variante B — "Operator's desk" (bodegón, 4:5)**
```
Close-up still life of an operator's desk: a headset resting on a closed notebook,
a dialer handset, a cup of coffee, and a printed call sheet with abstract blurred
rows. Warm morning light from the left, deep navy background, terracotta accent
object. Shallow depth of field, editorial magazine photography, fine grain.
Color palette: cream #FDF7F2, ink #1E293B, cobalt #0052B4, terracotta #E65C2E.
No readable text, no logos. Aspect ratio 4:5.
```

**Variante C — "Signal sculpture" (3D abstracto mate, 4:5)**
```
Abstract matte 3D sculpture of horizontal sound-wave bars that break into dots,
arranged on a warm cream pedestal. Terracotta orange bars fading into cobalt blue
bars, deep ink shadows, soft studio lighting, paper-like material texture,
minimal composition with generous negative space. Color palette: cream #FDF7F2,
ink #1E293B, cobalt #0052B4, terracotta #E65C2E. No text, no logos.
Aspect ratio 4:5.
```

### 5.2 Patrón de fondo / trust strip (16:9)
```
Seamless subtle background pattern of thin horizontal pulse lines, some segments
broken into small dots, on a warm cream paper texture. Ink navy lines with sparse
terracotta orange and cobalt blue accents. Very low contrast, calm, minimal.
No text, no logos. Aspect ratio 16:9.
```

### 5.3 Shift Ledger — iconografía / textura (1:1)
```
Minimal editorial illustration of a ledger sheet with abstract rows and columns,
a single orange pulse line crossing it, and a small cobalt stamp mark. Flat
paper texture, risograph print feel, limited palette: cream #FDF7F2, ink #1E293B,
cobalt #0052B4, terracotta #E65C2E. No readable text or numbers. Aspect ratio 1:1.
```

### 5.4 "One shift, three acts" — 3 imágenes cohesivas (3:2 cada una)

**Acto 1 — Before**
```
Editorial still life representing the start of a calling shift: a neatly stacked
list on paper, a laptop edge, a pen, a small clock showing early morning. Warm
cream background, deep navy shadows, one terracotta accent object. Calm, organized,
risograph-meets-photography mood. No text, no logos, no readable numbers.
Aspect ratio 3:2.
```

**Acto 2 — During**
```
Editorial photograph of a call floor in motion: blurred agent in headset in the
foreground, warm bokeh of monitors in the background, deep navy and cream palette
with a terracotta light accent. Sense of focus and rhythm, no readable screens.
35mm, shallow depth of field, film grain. No text, no logos. Aspect ratio 3:2.
```

**Acto 3 — After**
```
Editorial still life of end-of-shift review: a closed notebook, a phone face down,
a cup, late afternoon light casting long shadows on a cream desk. Deep navy
background, cobalt blue folder, terracotta orange sticky tab. Quiet, resolved mood.
No text, no logos. Aspect ratio 3:2.
```

### 5.5 PlatformBento — 3 direcciones de ilustración (1:1 por card)

> Elegir UNA dirección y generar las 6 cards con ese mismo estilo.

**Dirección 1 — "Risograph technical"**
```
Flat risograph-style editorial illustration of [CONCEPT], two-color print feel
with slight misregistration, bold simple shapes, warm cream paper background,
ink navy and terracotta orange, occasional cobalt blue. Generous negative space.
No text, no logos. Aspect ratio 1:1.
```
Reemplazar `[CONCEPT]` por: `parallel phone lines converging into one`, `rotating circular arrows around phone numbers`, `two puzzle pieces exchanging data`, `a whisper wave entering an ear piece`, `a dashboard with simple bar charts`, `a checklist with a shield`.

**Dirección 2 — "Matte 3D objects"**
```
Matte 3D illustration of [CONCEPT], soft studio lighting, paper-clay material,
rounded simple shapes, warm cream background, ink navy, terracotta orange and
cobalt blue accents, subtle shadow, minimal composition, generous negative space.
No text, no logos. Aspect ratio 1:1.
```
Reemplazar `[CONCEPT]` por: `stacked phone lines splitting into paths`, `a ring of numbers around a shield`, `two blocks exchanging arrows`, `a cone of sound waves toward a headset`, `floating dashboard cards`, `a stack of lists with a checkmark shield`.

**Dirección 3 — "Collage editorial"**
```
Mixed-media paper collage illustration of [CONCEPT], torn paper edges, halftone
dots, ink navy line work, terracotta orange and cobalt blue scraps on warm cream
paper. Hand-made editorial feel, generous negative space. No text, no logos.
Aspect ratio 1:1.
```
Reemplazar `[CONCEPT]` por los mismos 6 conceptos de arriba.

### 5.6 Number Health Console — 2 variantes (16:9)

**Variante A — consola oscura**
```
Dark control-room dashboard concept for phone number health: a large glowing
orange pulse waveform across a deep ink navy panel (#1E293B), small rows of
abstract status pills in cobalt blue and terracotta, minimal grid. Matte screen
glow, realistic reflection, clean modern UI aesthetic, no readable text or numbers.
Editorial product photography angle, slight perspective. Aspect ratio 16:9.
```

**Variante B — consola clara editorial**
```
Warm cream paper sheet printed with a thin minimal dashboard: a cobalt blue pulse
line, three small terracotta status dots, faint grid. Top-down flat lay, risograph
print texture, lots of negative space. No readable text or numbers. Aspect ratio 16:9.
```

### 5.7 Field Notes — retratos ficticios (1:1, on-brand)
```
Editorial black-and-white portrait of a fictional real-estate operator in a
headset, warm film grain, soft window light, deep shadows, neutral background.
Candid confident expression, documentary style, 85mm lens. No text, no logos.
Aspect ratio 1:1.
```
> Generate 4–5 different fictional portraits; do not claim they are real customers
> unless you have consent. Alternative: use initials-only cards and skip photos.

### 5.8 Case file / Success story — imagen editorial (16:9 o 4:3)
```
Editorial photograph of a small high-performing real-estate team gathered around
a table reviewing printed lists, one person pointing at a sheet, warm afternoon
light through blinds, cream walls, navy clothing accents, one terracotta orange
object. Documented moment, not posed, 35mm, film grain. No text, no logos, no
readable screens. Aspect ratio 16:9.
```

### 5.9 Recordings — 3 thumbnails (16:9 cada una)
```
Cinematic documentary thumbnail of [SCENE], moody warm and navy color grade,
shallow depth of field, subtle film grain, room for a play button in the center.
No text, no logos, no readable UI. Aspect ratio 16:9.
```
Escenas sugeridas: `a floor manager coaching an agent at a desk`, `a close-up of a headset and a hand writing notes`, `a wide shot of a busy call floor with warm lights`.

### 5.10 DiscoveryCloser — ilustración lateral (4:5)
```
Editorial still life of a single desk phone handset and a blank appointment card
on a warm cream surface, terracotta orange paperclip, deep navy shadow, soft
side light. Minimal, calm, premium, film grain. No text, no numbers, no logos.
Aspect ratio 4:5.
```

### 5.11 Footer / textura (21:9)
```
Wide abstract texture of fine horizontal pulse lines on deep ink navy (#1E293B),
sparse terracotta orange and cobalt blue dashes, very subtle noise, lots of empty
space for large typography. No text, no logos. Aspect ratio 21:9.
```

## 6. Cómo evaluar las opciones (scorecard)

Puntuar cada imagen de 1 a 5:

| Criterio | Peso |
| --- | --- |
| Coherencia con la paleta MateDial (`#0052B4`, `#E65C2E`, `#FDF7F2`, `#1E293B`) | 20% |
| Diferenciación clara respecto a Enzo (no parece el mismo sitio) | 25% |
| Legibilidad si se superpone texto HTML encima | 15% |
| Realismo/credibilidad para real estate (no stock genérico) | 20% |
| Versatilidad (funciona en desktop y mobile, se recorta bien) | 10% |
| Originalidad / factor de marca propia | 10% |

Regla rápida: si una imagen podría aparecer tal cual en la home de Enzo, se descarta.

## 7. Entregables y siguiente paso

- 3 boards de dirección visual (A / B / C) usando los prompts 5.1, 5.4 y 5.5.
- Selección de una dirección con el scorecard de la sección 6.
- A partir de la ganadora: brief de copy nueva por sección (sin frases de Enzo), assets finales y luego implementación en Astro.
