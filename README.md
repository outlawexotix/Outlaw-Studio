# 🎬 Outlaw Studio

> **A powerful AI development environment featuring the Forge system for local LLM interaction, agent orchestration, and intelligent automation.**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Ollama](https://img.shields.io/badge/Ollama-Required-green.svg)](https://ollama.ai/)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Windows](#windows-installation)
  - [Linux](#linux-installation)
  - [Docker](#docker-installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Agents](#agents)
- [API Documentation](#api-documentation)
- [Contributing](#contributing)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## 🎯 Overview

**Outlaw Studio** is a comprehensive AI development platform that combines local LLM capabilities with a sophisticated agent system called "Forge". It provides multiple interfaces (API, TUI, Web) for interacting with AI models, managing context and memory, and orchestrating intelligent agents.

Built for developers, researchers, and AI enthusiasts who want full control over their AI infrastructure without relying on cloud services.

---

## ✨ Features

### 🤖 Core Capabilities
- **Local LLM Integration** - Powered by Ollama for privacy and control
- **Multi-Modal Interaction** - Text, voice input/output support
- **Agent Orchestration** - Forge system for managing AI agents
- **Context Management** - Persistent memory and conversation context
- **Cross-Platform** - Windows and Linux support

### 🛠️ Forge System
- **RESTful API** (`forge_api.py`) - HTTP API for programmatic access
- **Terminal UI** (`forge_tui.py`) - Interactive command-line interface
- **Web Interface** (`forge_web/`) - Browser-based GUI
- **Archivist** (`archivist.py`) - Knowledge management and retrieval
- **Voice Module** (`voice_module.py`) - Speech-to-text and text-to-speech

### 🐳 Deployment Options
- **Docker Support** - Containerized deployment with docker-compose
- **Native Installation** - Direct Python installation
- **Portable Setup** - Self-contained Ollama binaries

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────┐
│         User Interfaces                  │
│  ┌──────────┬──────────┬──────────┐    │
│  │   Web    │   TUI    │   API    │    │
│  └──────────┴──────────┴──────────┘    │
└─────────────────────────────────────────┘
                   │
┌─────────────────────────────────────────┐
│         Forge Core                       │
│  ┌──────────────────────────────────┐  │
│  │  Archivist  │  Voice  │  Agents  │  │
│  └──────────────────────────────────┘  │
└─────────────────────────────────────────┘
                   │
┌─────────────────────────────────────────┐
│         Data Layer                       │
│  ┌──────────┬──────────────────────┐   │
│  │ Context  │  Memory  │  Models   │   │
│  └──────────┴──────────────────────┘   │
└─────────────────────────────────────────┘
                   │
┌─────────────────────────────────────────┐
│         Ollama (Local LLM)              │
└─────────────────────────────────────────┘
```

---

## 📦 Prerequisites

### Required
- **Python 3.8+** - [Download](https://www.python.org/downloads/)
- **Ollama** - [Download](https://ollama.ai/) (or use included Windows binaries)
- **Git** - [Download](https://git-scm.com/downloads)

### Optional
- **Docker & Docker Compose** - For containerized deployment
- **CUDA/ROCm** - For GPU acceleration (highly recommended)
- **FFmpeg** - For voice module functionality

### System Requirements
- **RAM**: 8GB minimum, 16GB+ recommended
- **Disk**: 10GB+ free space (models require significant storage)
- **GPU**: Optional but strongly recommended for performance

---

## 🚀 Installation

### Windows Installation

1. **Clone the repository**
   ```powershell
   git clone https://github.com/outlawexotix/Outlaw-Studio.git
   cd Outlaw-Studio
   ```

2. **Run the setup script**
   ```powershell
   .\Windows\Setup.ps1
   ```

3. **Start Outlaw Studio**
   ```powershell
   .\Windows\Run.ps1
   ```

The setup script will:
- Install Python dependencies
- Set up Ollama (or use included binaries)
- Pull required AI models
- Initialize data directories

### Linux Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/outlawexotix/Outlaw-Studio.git
   cd Outlaw-Studio
   ```

2. **Make scripts executable**
   ```bash
   chmod +x Linux/Setup.sh Linux/Run.sh
   ```

3. **Run setup**
   ```bash
   ./Linux/Setup.sh
   ```

4. **Start Outlaw Studio**
   ```bash
   ./Linux/Run.sh
   ```

### Docker Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/outlawexotix/Outlaw-Studio.git
   cd Outlaw-Studio
   ```

2. **Start with Docker Compose**
   ```bash
   cd Common
   docker-compose up -d
   ```

3. **Access the services**
   - API: `http://localhost:5000`
   - Web UI: `http://localhost:8080`
   - Ollama: `http://localhost:11434`

---

## 💡 Usage

### API Server

Start the Forge API:
```bash
cd Common/Forge
python forge_api.py
```

Example API request:
```bash
curl -X POST http://localhost:5000/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Explain quantum computing", "model": "llama2"}'
```

### Terminal UI

Launch the interactive TUI:
```bash
cd Common/Forge
python forge_tui.py
```

Features:
- Real-time chat interface
- Model switching
- Context management
- Command history

### Web Interface

Open `Common/Forge/forge_web/index.html` in your browser or serve it:
```bash
cd Common/Forge/forge_web
python -m http.server 8080
```

Then visit `http://localhost:8080`

### Voice Module

```python
from voice_module import VoiceModule

voice = VoiceModule()

# Speech-to-text
text = voice.transcribe("audio.wav")

# Text-to-speech
voice.synthesize("Hello from Outlaw Studio", output="output.wav")
```

---

## 📁 Project Structure

```
Outlaw-Studio/
├── Common/                  # Cross-platform core
│   ├── Forge/              # Main application code
│   │   ├── forge_api.py    # REST API server
│   │   ├── forge_tui.py    # Terminal UI
│   │   ├── archivist.py    # Knowledge management
│   │   ├── voice_module.py # Voice I/O
│   │   ├── requirements.txt
│   │   └── forge_web/      # Web interface
│   │       └── index.html
│   ├── Data/               # Runtime data
│   │   ├── Context/        # Conversation contexts
│   │   └── Memory/         # Persistent memory
│   ├── docker-compose.yml  # Docker orchestration
│   └── Dockerfile.api      # API container
├── Windows/                # Windows-specific
│   ├── Setup.ps1           # Installation script
│   ├── Run.ps1             # Launch script
│   └── Ollama/             # Ollama binaries (gitignored)
├── Linux/                  # Linux-specific
│   ├── Setup.sh            # Installation script
│   └── Run.sh              # Launch script
├── .gitignore
├── README.md
└── AGENTS.md               # Agent documentation
```

---

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the `Common/Forge/` directory:

```env
# Ollama Configuration
OLLAMA_HOST=http://localhost:11434
DEFAULT_MODEL=llama2

# API Configuration
API_PORT=5000
API_HOST=0.0.0.0

# Voice Module
ENABLE_VOICE=true
VOICE_LANGUAGE=en-US

# Data Paths
CONTEXT_DIR=../Data/Context
MEMORY_DIR=../Data/Memory

# Logging
LOG_LEVEL=INFO
LOG_FILE=outlaw_studio.log
```

### Model Configuration

Pull Ollama models:
```bash
ollama pull llama2          # General purpose
ollama pull codellama       # Code generation
ollama pull mistral         # Fast inference
ollama pull llama2:13b      # Larger model
```

---

## 🤖 Agents

See [AGENTS.md](./AGENTS.md) for detailed agent documentation.

Quick example:
```python
from archivist import Archivist

archivist = Archivist()

# Store knowledge
archivist.store("Python is a programming language", context="tech")

# Retrieve knowledge
results = archivist.search("programming language")
```

---

## 📖 API Documentation

### Key Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/generate` | Generate text from prompt |
| POST | `/chat` | Multi-turn conversation |
| GET | `/models` | List available models |
| POST | `/voice/transcribe` | Speech-to-text |
| POST | `/memory/store` | Store data |
| GET | `/memory/retrieve` | Retrieve data |

Full API docs: See `docs/API.md` (coming soon)

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 🐛 Troubleshooting

### Ollama Not Found
```bash
# Windows
.\Windows\Ollama\ollama.exe serve

# Linux
sudo systemctl start ollama
```

### Port Already in Use
Change the port in `.env`:
```env
API_PORT=5001
```

### GPU Not Detected
Ensure CUDA/ROCm drivers are installed:
```bash
# Check NVIDIA
nvidia-smi

# Check AMD
rocm-smi
```

### Python Dependencies Failed
```bash
pip install --upgrade pip
pip install -r Common/Forge/requirements.txt --no-cache-dir
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [Ollama](https://ollama.ai/) - Local LLM runtime
- [LLaMA](https://ai.meta.com/llama/) - Base models
- The open-source AI community

---

## 📬 Contact

- **GitHub**: [@outlawexotix](https://github.com/outlawexotix)
- **Issues**: [GitHub Issues](https://github.com/outlawexotix/Outlaw-Studio/issues)

---

**Made with ❤️ by the Outlaw Studio Team**