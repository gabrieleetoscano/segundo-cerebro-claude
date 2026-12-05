# Práctica guiada — Mi segundo cerebro con Claude Code y Obsidian

*Los nombres de botones y menús van en **negrita**. Si tu Obsidian está en otro idioma, guíate por el sitio, no por la palabra.*

## Antes de empezar

- **Un plan de Claude con Claude Code:** Pro, Max, Team, Enterprise o una cuenta de la Consola. El plan gratuito no incluye Claude Code. [Fuente: Claude Code — Setup]
- **Windows 10 1809 o posterior**, 4 GB de RAM y conexión a internet. [Fuente: Claude Code — Setup]
- **Este repositorio** descargado: la carpeta `vault-inicial`, la carpeta `para-despues` y `prompts.md`.

## 1 · Instala Obsidian

Descárgalo desde la web oficial, obsidian.md (hay versión para Windows, Mac, Linux y móvil), e instálalo. Es gratis y no hace falta crear una cuenta. [Fuente: Obsidian — License overview]

**Hecho cuando** Obsidian se abre y te enseña la pantalla para crear o abrir un vault.

## 2 · Prepara la carpeta del vault

Copia la carpeta `vault-inicial` a `C:\segundo-cerebro`. No la pongas dentro de otro vault. [Fuente: Obsidian — How Obsidian stores data]

**Hecho cuando** en `C:\segundo-cerebro` ves `CLAUDE.md`, `raw` (con cuatro archivos) y `wiki` (vacía).

## 3 · Ábrela como vault

En Obsidian, a la derecha de **Open folder as vault**, haz clic en **Open** y elige `C:\segundo-cerebro`. Obsidian crea dentro una carpeta `.obsidian` con sus ajustes: no la toques. [Fuentes: Obsidian — Create a vault; How Obsidian stores data]

**Hecho cuando** en la barra lateral ves `raw` y `wiki` y puedes abrir una de las fuentes.

## 4 · Instala Claude Code

Abre PowerShell (también vale la terminal de Visual Studio Code o PyCharm) y pega:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Cierra PowerShell, abre uno nuevo y comprueba la versión. [Fuente: Claude Code — Quickstart]

```powershell
claude --version
```

**Hecho cuando** ves un número de versión seguido de `(Claude Code)`.

## 5 · Arranca Claude Code dentro del vault, en modo manual

```powershell
cd C:\segundo-cerebro
claude --permission-mode manual
```

En modo manual Claude te pide permiso antes de cada acción. La primera vez te pedirá iniciar sesión y, como es una carpeta nueva, si confías en ella: acepta. [Fuentes: Claude Code — Quickstart; Permission modes; Security]

**Hecho cuando** Claude Code está abierto en la carpeta y en la barra de estado ves «manual mode on».

## 6 · Prepara la estructura

Usa el prompt 1. Aprueba la creación de carpetas y archivos.

**Hecho cuando** en `wiki` existen `index.md`, `log.md`, `overview.md` y las carpetas `fuentes`, `conceptos` y `sintesis`, y `raw` no ha cambiado.

## 7 · Abre la vista gráfica

En Obsidian: **Settings** → **Appearance** → activa **Show ribbon** (el menú de iconos a la izquierda). En el menú, haz clic en **Open graph view**. También la encuentras en la paleta de comandos: **Graph view: Open graph view**. [Fuente: Obsidian — Graph view]

**Hecho cuando** ves los archivos del vault como puntos.

## 8 · Ingest de las cuatro fuentes

Usa el prompt 2. Lee el plan antes de darle el OK y, mientras trabaja, mira cómo crece la vista gráfica.

**Hecho cuando** hay una página por fuente en `wiki/fuentes`, varias páginas en `wiki/conceptos` con enlaces `[[ ]]` y una línea «Fuentes», `index.md` las lista todas, `log.md` tiene una línea de ingest y los archivos de `raw` siguen igual.

## 9 · Pregunta a tu wiki

Usa el prompt 3. Si no te dice de dónde lo ha sacado, pregúntale en qué páginas ha encontrado cada dato, y abre una para comprobarlo. Si quieres guardar la respuesta, usa el prompt 4.

**Hecho cuando** la respuesta cita páginas que existen y lo que dice está en ellas.

## 10 · La prueba trampa

Usa el prompt 5: pregunta por los joins de PySpark, que no están en las fuentes.

**Hecho cuando** Claude dice que no está en la wiki. Si se lo inventa, recuérdale la regla de CLAUDE.md y repite la pregunta.

## 11 · Una fuente que contradice a otra

Copia a `raw` el archivo de `para-despues` (si prefieres, guarda en `raw` con Obsidian Web Clipper la página de Microsoft Learn «Dataflow Gen2 with CI/CD and Git integration»). Limpia el chat o abre una sesión nueva de Claude Code y usa el prompt 6. [Fuentes: Microsoft Learn — Dataflow Gen2 with CI/CD and Git integration; Obsidian — Web Clipper]

**Hecho cuando** Claude te enseña el conflicto (en los apuntes de 2025 la casilla de CI/CD era opcional y el botón final era **Publish**; según Microsoft Learn, desde abril de 2026 todos los Dataflow Gen2 nuevos se crean con CI/CD y se termina con **Save and run**), espera tu OK, actualiza la página de Dataflow Gen2 marcando el dato superado y añade la línea al log.

## 12 · Revisión de salud

Usa el prompt 7.

**Hecho cuando** te da una lista (contradicciones, páginas huérfanas, enlaces que faltan) y espera tu OK antes de cambiar nada.

## Fuentes de la práctica (consultadas el 25/11/2026)

- [Andrej Karpathy — llm-wiki (gist)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [Obsidian — License overview](https://obsidian.md/license)
- [Obsidian — How Obsidian stores data](https://obsidian.md/help/data-storage)
- [Obsidian — Create a vault](https://obsidian.md/help/vault)
- [Obsidian — Graph view](https://obsidian.md/help/plugins/graph)
- [Obsidian — Web Clipper](https://obsidian.md/help/web-clipper)
- [Claude Code — Setup](https://code.claude.com/docs/en/setup)
- [Claude Code — Quickstart](https://code.claude.com/docs/en/quickstart)
- [Claude Code — Permission modes](https://code.claude.com/docs/en/permission-modes)
- [Claude Code — Security](https://code.claude.com/docs/en/security)
- [Microsoft Learn — Dataflow Gen2 with CI/CD and Git integration](https://learn.microsoft.com/fabric/data-factory/dataflow-gen2-cicd-and-git-integration)
