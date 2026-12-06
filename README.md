# 🧠 AI Self-Hosting Stack

**Welcome to my first GitHub repository! Any recommendations, suggestions, and contributions are greatly appreciated.**

This repository contains my Docker Compose configuration for a self-hosted AI environment. It currently consists of **five services**, with more potentially coming in future releases.

## ⚙️ Included Services

| Service | Description |
|---|---|
| 🦙 Ollama | Runs and manages local large language models such as Qwen and Llama (configured with experimental Intel Vulkan GPU support) |
| 💬 Open WebUI | Provides a ChatGPT-style interface for interacting with local AI models |
| 🎙️ Kokoro TTS | An open-source, 82-million-parameter text-to-speech model (`cpu` container) |
| 🗣️ Whisper STT | Local speech-to-text transcription powered by Speaches (`latest-cpu` container) |
| 🎨 ComfyUI | A node-based interface for building visual AI workflows and image-generation pipelines |

## ✨ Features

- 🐳 Containerized using Docker Compose
- 🧠 Local AI model management through Ollama
- 💬 Browser-based AI interface
- 🎙️ CPU-based text-to-speech integration
- 🗣️ CPU-based speech-to-text transcription integration
- 🎨 Visual AI workflow integration
- 💾 Persistent Docker volumes
- 🔧 Modular service architecture
- 🖥️ Experimental Intel GPU acceleration configuration (with CPU fallbacks for audio services)

## 📋 Version History

### 🗣️ Version 1.4 — Whisper STT Integration

- Added Whisper STT (`speaches:latest-cpu`) as the fifth service.
- Introduced CPU-based local speech-to-text transcription capabilities.
- Added persistent Hugging Face cache storage (`whisper_cache`) for Whisper models.
- Expanded the project into a five-service multimodal AI stack.

### 🚀 Version 1.3 — ComfyUI Integration

- Added ComfyUI as the fourth service.
- Introduced node-based visual AI workflow capabilities.
- Added persistent storage for ComfyUI.
- Expanded the project into a four-service AI stack.

### 🎙️ Version 1.2 — Kokoro Integration

- Added Kokoro TTS (`kokoro-fastapi-cpu`).
- Expanded the stack to three services.

### 🧠 Version 1.0 — Initial Release

- Introduced the initial Docker Compose configuration.
- Added Ollama and Open WebUI.

## ⚠️ Disclaimer

This project is primarily intended for experimentation, learning, and self-hosting.

The configuration has not been fully deployment-tested. Hardware acceleration and service compatibility may vary depending on the host system.

AI models and image-generation checkpoints must be downloaded separately where required.

## 🤝 Contributions

Have a recommendation, suggestion, or improvement?

Feel free to open an issue or submit a pull request!

All constructive feedback is appreciated.

---

**Made with 🐳, YAML, and a mechanical keyboard**
            ***by phillynewcoder***
