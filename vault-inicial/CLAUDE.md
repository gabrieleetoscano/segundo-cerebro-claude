# Mi segundo cerebro — reglas para Claude

Este vault es mi wiki de estudio: datos, BI e ingeniería de datos. Sigue el patrón LLM Wiki de Andrej Karpathy. Yo traigo las fuentes y hago las preguntas; tú escribes y mantienes la wiki. Lo abro en Obsidian.

## Estructura

- `raw/` — mis fuentes. Solo lectura: nunca las modifiques, muevas ni borres.
- `wiki/` — la wiki. La escribes tú.
  - `wiki/fuentes/` — una página-resumen por cada archivo de `raw/`.
  - `wiki/conceptos/` — una página por concepto.
  - `wiki/sintesis/` — comparaciones y respuestas que merece la pena guardar.
  - `wiki/index.md` — catálogo de todas las páginas: enlace y una línea de resumen, agrupado por tema.
  - `wiki/log.md` — registro cronológico. Solo se añaden líneas al final.
  - `wiki/overview.md` — la visión general del vault, en pocas líneas.

## Cómo escribir una página

- Nombre del archivo corto y en español (ejemplo: `Lakehouse.md`).
- Empieza con una definición de una o dos frases, y después la explicación.
- Enlaza las páginas relacionadas con `[[Nombre de la página]]` dentro del texto.
- Termina con una línea `Fuentes:` con enlaces a las páginas de `wiki/fuentes/` de donde sale cada dato.
- Escribe solo lo que dicen las fuentes de `raw/`. No añadas conocimiento tuyo.

## Ingest (cuando te diga que proceses una fuente)

1. Lee la fuente de `raw/`.
2. Enséñame en pocas líneas lo que vas a añadir y qué páginas vas a crear o cambiar. Espera mi OK.
3. Crea su página en `wiki/fuentes/`, crea o actualiza las páginas de `wiki/conceptos/` y añade los enlaces.
4. Si la fuente contradice algo que ya está en la wiki, enséñame el conflicto antes de cambiar nada. Si la fuente nueva es más reciente, actualiza la página, marca el dato antiguo como superado e indica qué fuente lo sustituye. Si no está claro cuál es más reciente, pregúntame.
5. Actualiza `wiki/index.md`, `wiki/overview.md` si cambia, y añade al final de `wiki/log.md` una línea así: `## [AAAA-MM-DD] ingest | Título de la fuente`.

## Preguntas

- Lee primero `wiki/index.md` y después solo las páginas que necesites.
- Responde solo con lo que está en la wiki y cita las páginas con `[[ ]]`.
- Si la respuesta no está en la wiki, di «No está en mi wiki». No te la inventes ni la completes con conocimiento general.
- Si te digo «guárdalo», guarda la respuesta como página en `wiki/sintesis/`, añádela al índice y escribe una línea `query` en el log.

## Revisión de salud (lint)

Cuando te pida una revisión, busca: contradicciones entre páginas, datos superados por fuentes más nuevas, páginas huérfanas sin enlaces entrantes, conceptos que se mencionan sin página propia y enlaces que faltan. Enséñame la lista y espera mi OK antes de cambiar nada. Después escribe una línea `lint` en el log.

## Siempre

- No borres archivos.
- Antes de crear o cambiar páginas, enséñame qué vas a hacer.
