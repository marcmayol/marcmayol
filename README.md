<h1 align="center">Hola, soy Marc 👋</h1>

<p align="center">
  <b>Gen AI Tech Lead</b> · IA generativa <i>on-device</i> desde Mallorca 🏝️
</p>

<p align="center">
  <a href="https://marcmayol.com/"><img src="https://img.shields.io/badge/Web-marcmayol.com-1f6feb?style=flat-square&logo=astro&logoColor=white"></a>
  <a href="https://huggingface.co/natzx94"><img src="https://img.shields.io/badge/Hugging%20Face-natzx94-FFD21E?style=flat-square&logo=huggingface&logoColor=black"></a>
  <a href="https://twitter.com/srmarcmayol"><img src="https://img.shields.io/badge/X-@srmarcmayol-000000?style=flat-square&logo=x&logoColor=white"></a>
</p>

---

Entreno **LLMs y VLMs** para que corran **en el móvil** y hablen idiomas que los grandes modelos
ignoran. Me muevo por todo el recorrido: construir el dataset, hacer el *fine-tuning* (LoRA,
abliteration, destilación), cuantizar y desplegar *on-device*, y llevarlo hasta una app real.

> Creo que la IA más interesante no está en la nube: está corriendo en tu bolsillo, sin enviar
> tus datos a ningún sitio.

También hago herramientas en **Rust** para agentes de código (Claude Code, Codex, Gemini CLI…):
un binario, sin dependencias, todo en local.

## 🧠 Omoikane

<p align="center">
  <a href="https://github.com/marcmayol/omoikane"><img src="https://raw.githubusercontent.com/marcmayol/omoikane/master/assets/banner.png" alt="Omoikane" width="100%"></a>
</p>

**[Omoikane](https://github.com/marcmayol/omoikane)** es memoria a largo plazo para agentes de código.
Lo que el agente aprende en una sesión (un fallo que solo pasa en Windows, por qué elegisteis una
librería, cómo quieres los commits) vuelve en la siguiente sin que tenga que buscarlo.

- **Recuerda solo**: cuando lo que escribes tiene que ver con algo guardado, se lo pasa al agente en unos 35 ms; si no, calla.
- **Entiende otras palabras** en 101 idiomas. En el [benchmark público](https://github.com/marcmayol/omoikane-bench) acierta a la primera en el 89 % de las preguntas.
- **Un binario y un fichero SQLite**: sin Python, Node ni Docker; Windows, Linux y macOS.
- **15 agentes, una memoria**, sincronizada entre ordenadores y con tu equipo por un repo git tuyo, cifrado.
- **Segundo cerebro**: `omoi brain` abre el grafo de todo lo que sabe en el navegador.

```text
/plugin marketplace add marcmayol/drac-plugins
/plugin install omoikane@drac
```

<p align="center">
  <a href="https://github.com/marcmayol/omoikane"><img src="https://img.shields.io/github/stars/marcmayol/omoikane?style=flat-square&logo=github&label=Omoikane"></a>
  <a href="https://github.com/marcmayol/omoikane/releases/latest"><img src="https://img.shields.io/github/v/release/marcmayol/omoikane?style=flat-square&label=versi%C3%B3n"></a>
  <a href="https://crates.io/crates/omoikane"><img src="https://img.shields.io/crates/v/omoikane?style=flat-square&logo=rust&label=crates.io"></a>
</p>

## 🐉 drac-plugins

**[drac-plugins](https://github.com/marcmayol/drac-plugins)** es mi marketplace de plugins y mods para
Claude Code. Se añade una vez y cada plugin se instala con un comando, sin pasos aparte:

```text
/plugin marketplace add marcmayol/drac-plugins
```

| Plugin | Qué hace |
|---|---|
| **[omoikane](https://github.com/marcmayol/omoikane)** | Memoria a largo plazo con recuerdo automático. |
| **[aloud](https://github.com/marcmayol/aloud)** | Lee en voz alta las respuestas del agente, en local. |
| **[verify-seo-for-agents](https://github.com/marcmayol/verify-seo-for-agents)** | Comprueba si una web está lista para agentes de IA y dice cómo arreglar lo que falla. |
| **[creality-print](https://github.com/marcmayol/claude-code-creality-print-plugin)** | Lamina con Creality Print y maneja impresoras K2, K1… desde Claude Code. |
| **[humanizar](https://github.com/marcmayol/drac-plugins)** | Limpia y puntúa textos en español para que no suenen a IA. |
| **[meter](https://github.com/marcmayol/drac-plugins)** · **[context-bar](https://github.com/marcmayol/drac-plugins)** | Uso del plan (5 h, semana, mes) y la ventana de contexto en el pie del prompt. |
| **[clickable-paths](https://github.com/marcmayol/drac-plugins)** | Ctrl+clic en una ruta de la respuesta abre el archivo. |

## 🔥 IA on-device

| | Proyecto | Qué es |
|---|---|---|
| 🐉 | **[EsDrac](https://github.com/marcmayol/EsDrac)** | El **primer LLM que habla mallorquí** (*es, sa, ses*), no solo catalán estándar. Qwen2.5-7B abliterado + LoRA, des-censurado y con *tool-calling*. [Modelo en HF ↗](https://huggingface.co/natzx94/EsDrac-v1-7B) |
| 🍳 | **[On-Device AI Cookbook](https://github.com/marcmayol/on-device-ai-cookbook)** | Recetas **probadas en la práctica** para entrenar y desplegar IA en local: Blackwell, litert-torch, abliteration, cuantización. Con los errores y los *fixes* reales. |

## 🤝 Contribuciones open source

| | Repo | Contribución |
|---|---|---|
| <img src="https://github.com/microsoft.png" width="20"> | **[microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit)** | Traducción al **español** del README y el Quickstart, integrada en la web de docs. [#3673 ↗](https://github.com/microsoft/agent-governance-toolkit/pull/3673) ![Merged](https://img.shields.io/badge/PR-merged-8957e5?style=flat-square&logo=github) |
| <img src="https://github.com/ericrisco.png" width="20"> | **[ericrisco/embeddinggemma2-localsearch](https://github.com/ericrisco/embeddinggemma2-localsearch)** | Arreglos para **Windows** (el índice petaba al guardar), reindexado incremental y coincidencia exacta de códigos en la búsqueda. [#1 ↗](https://github.com/ericrisco/embeddinggemma2-localsearch/pull/1) ![Merged](https://img.shields.io/badge/PR-merged-8957e5?style=flat-square&logo=github) |
| <img src="https://github.com/NVIDIA-Medtech.png" width="20"> | **[NVIDIA-Medtech/NV-Reason-CT](https://github.com/NVIDIA-Medtech/NV-Reason-CT)** | Traducción al **español** del README. [#12 ↗](https://github.com/NVIDIA-Medtech/NV-Reason-CT/pull/12) ![Open](https://img.shields.io/badge/PR-abierta-238636?style=flat-square&logo=github) |

## 🛠️ En qué trabajo

- **Fine-tuning** — LoRA, QLoRA, *full fine-tune*, destilación, merges (SLERP), **abliteration**.
- **On-device** — GGUF + llama.cpp, MediaPipe / LiteRT-LM, cuantización int4/int8 para móvil.
- **Lenguas minoritarias** — llevar el mallorquí (y otras lenguas bajo-recurso) a modelos que las hablen de verdad.
- **Herramientas para agentes** — memoria, plugins y mods para Claude Code y otros agentes, en Rust.
- **Hardware de consumo** — todo entrenado en una RTX 5070 Ti (Blackwell, 16 GB); peleándome con lo que aún no funciona en GPUs nuevas.

`Rust` · `PyTorch` · `transformers` · `PEFT / TRL` · `llama.cpp` · `Kotlin / Jetpack Compose` · `Python`

## 📫 Dónde encontrarme

- 🌐 Blog y proyectos → **[marcmayol.com](https://marcmayol.com/)**
- 🤗 Modelos y datasets → **[huggingface.co/natzx94](https://huggingface.co/natzx94)**
- 🐦 X → **[@srmarcmayol](https://twitter.com/srmarcmayol)**

<p align="center"><i>Fet a Mallorca. 🐉</i></p>
