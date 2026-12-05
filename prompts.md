# Prompts — Mi segundo cerebro con Claude Code y Obsidian

Se copian tal cual en Claude Code, dentro de la carpeta del vault.

## 0 · Arrancar Claude Code en el vault (PowerShell)

```powershell
cd C:\segundo-cerebro
claude --permission-mode manual
```

## 1 · Preparar la estructura

```text
Lee CLAUDE.md. Prepara la estructura de la wiki que describe: las carpetas wiki/fuentes, wiki/conceptos y wiki/sintesis, y los archivos wiki/index.md, wiki/log.md y wiki/overview.md, con solo una línea de título. No proceses ninguna fuente todavía.
```

## 2 · Ingest de las cuatro fuentes

```text
Procesa las cuatro fuentes de raw siguiendo el proceso de ingest de CLAUDE.md. Antes de escribir, enséñame el plan: qué páginas vas a crear y qué conceptos salen de cada fuente.
```

## 3 · Preguntar

```text
Usando solo mi wiki: ¿qué diferencia hay entre Files y Tables en un lakehouse, y qué tiene que ver con Spark? Cita las páginas que usas.
```

## 4 · (Opcional) Guardar la respuesta

```text
Guárdalo: crea una página de síntesis con esta respuesta y añádela al índice y al log.
```

## 5 · La prueba trampa

```text
Usando solo mi wiki: ¿cómo se hace un join entre dos DataFrames en PySpark?
```

## 6 · Fuente nueva que contradice a una vieja (en una sesión nueva)

Antes, copia a `raw` el archivo de `para-despues`.

```text
He añadido en raw una fuente nueva sobre Dataflow Gen2. Procésala siguiendo CLAUDE.md. Si contradice algo de la wiki, enséñame el conflicto y qué vas a cambiar antes de hacerlo.
```

## 7 · Revisión de salud

```text
Haz una revisión de salud de toda la wiki siguiendo CLAUDE.md: contradicciones, datos superados, páginas huérfanas, conceptos sin página y enlaces que faltan. Enséñame la lista y espera mi OK.
```
