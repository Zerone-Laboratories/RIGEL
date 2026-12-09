# RIGEL - Open Source AI Assistant & Multi-LLM Agentic Engine

<div align="center">
  <img src="assets/rigel_logo.png" alt="RIGEL AI Assistant Logo - Open Source Multi-LLM Engine" width="300"/>
  
  [![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
  [![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
  [![Ollama](https://img.shields.io/badge/Ollama-Compatible-green.svg)](https://ollama.ai)
  [![Groq](https://img.shields.io/badge/Groq-Supported-orange.svg)](https://groq.com)
</div>

## Table of Contents

- [Overview](#overview)
- [Project Status](#project-status)
- [Features](#features)
- [Supported Backends](#supported-backends)
- [Installation](#installation)
- [Quick Start](#quick-start)
  - [Main Launcher (Recommended)](#main-launcher-recommended)
  - [D-Bus Server (Linux Desktop Integration)](#d-bus-server-linux-desktop-integration)
  - [Web Server (HTTP REST API)](#web-server-http-rest-api)
  - [Starting the MCP Server](#starting-the-mcp-server-on-a-separate-instance)
  - [Configuring MCP Servers](#configuring-mcp-servers)
  - [Using the D-Bus Service](#using-the-d-bus-service)
- [Browser Automation Workflows](#browser-automation-workflows)
- [Voice Features](#voice-features)
  - [Voice Synthesis (Text-to-Speech)](#voice-synthesis-text-to-speech)
  - [Voice Model Selection](#voice-model-selection)
  - [Voice Cloning](#voice-cloning)
  - [Voice Recognition (Speech-to-Text)](#voice-recognition-speech-to-text)
  - [Voice Requirements](#voice-requirements)
  - [D-Bus Voice Endpoints](#d-bus-voice-endpoints)
- [Basic Usage Examples](#basic-usage-with-ollama)
  - [Usage with Ollama](#basic-usage-with-ollama)
  - [Usage with Groq](#basic-usage-with-groq)
  - [Usage with Memory](#usage-with-memory)
  - [Visual Inference](#visual-inference)
- [Project Structure](#project-structure)
- [API Reference](#api-reference)
- [Message Format](#message-format)
- [RAG (Retrieval-Augmented Generation)](#rag-retrieval-augmented-generation)
- [MCP (Model Context Protocol) Tools](#mcp-model-context-protocol-tools)
  - [Key MCP Capabilities](#key-mcp-capabilities)
  - [MCP Server Configuration](#mcp-server-configuration)
  - [Available MCP Tools](#available-mcp-tools)
  - [MCP Usage Examples](#mcp-usage-examples)
  - [MCP Setup Instructions](#mcp-setup-instructions)
- [D-Bus Server](#d-bus-server-1)
  - [D-Bus Interface Details](#d-bus-interface-details)
  - [Available D-Bus Endpoints](#available-d-bus-endpoints)
  - [Running the D-Bus Server](#running-the-d-bus-server)
  - [D-Bus Client Examples](#d-bus-client-examples)
- [Web Server](#web-server)
  - [Web API Endpoints](#web-api-endpoints)
  - [Running the Web Server](#running-the-web-server)
  - [Web API Usage Examples](#web-api-usage-examples)
- [Environment Variables](#environment-variables)
- [Logging](#logging)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)
- [Support](#support)

---

Hello World !

> Zerone Laboratories - Rigel Engine v5.0.0 [Developer Beta]

**Open-source Hybrid AI Assistant & Virtual Assistant Engine**  
Multi-LLM backend support | Agentic AI | Local & Cloud Inference | D-Bus Integration | Python AI Framework

Powered by multiple LLM backends (Ollama, Groq, LLAMA.cpp), designed for flexible AI inference, decision-making, and system integration.

- Agentic Inference + Natural conversation
- Plug-and-play multi-LLM support
- DBus interface for OS-level integration
- Modular, extensible, and developer-friendly
- Build it. Hack it. Make it yours.

**What makes RIGEL special?**
RIGEL bridges the gap between powerful AI models and practical system integration. Whether you're building a personal AI assistant, developing chatbots, creating AI-powered applications, or researching agentic AI systems, RIGEL provides the foundation you need with support for both local privacy-focused inference and high-performance cloud models.

> [!WARNING]
> RIGEL Engine is still in developer-beta stage. Bugs may present. The code will be well structured in the public release and more features will be added!.

## Example Tool built using RIGEL Engine

### Rigel-Runtime Shell

<div align="center">
  <img src="assets/Demo.gif" alt="RIGEL Demo" width="800"/>
</div>

Repository for this tool: [https://github.com/Zerone-Laboratories/RIGEL-Runtime]

## Overview

RIGEL is a powerful **open-source multi-agentic AI engine** and **virtual assistant framework** that provides a unified interface for multiple language model backends. Built with extensibility in mind, it supports both **local AI inference via Ollama** and **cloud-based inference through Groq**.

**Perfect for developers building AI applications, chatbots, virtual assistants, and agentic AI systems.**

Key capabilities:

- **Multi-LLM Support**: Ollama (local), Groq (cloud), LLAMA.cpp, Transformers
- **Agentic AI**: Advanced reasoning, thinking, and decision-making
- **System Integration**: D-Bus server for OS-level AI assistance
- **MCP Tools**: File management, system commands, real-time information, and rich system/device interaction with configurable server support
- **Voice Interface**: Local speech-to-text and text-to-speech capabilities
- **Vector Memory Retrieval**: `/query-with-memory` uses vector session retrieval to bring in relevant historical context.
- **Natural Language Routing**: Memory-first tool delegation through `/rigel-natural-language`
- **Image Analysis**: Vision-powered image understanding via `/analyze-image`
- **Memory Management**: Persistent conversation threads
- **Extensible**: Plugin architecture for custom capabilities and MCP server integration

Aims to act as a central AI server for multiple agentic-based clients and AI-powered applications.

## Project Status

| Feature                                        | Status    |
| ---------------------------------------------- | --------- |
| Inference with Ollama                          | ✓         |
| Inference with Groq                            | ✓         |
| Inference with LLAMA.cpp (CUDA/Vulkan Compute) | -         |
| Inference with transformers                    | -         |
| Thinking                                       | ✓         |
| MCP                                            | ✓         |
| Dbus Server                                    | ✓         |
| RAG                                            | ✓	     |
| Memory                                         | ✓         |
| Local Voice Recognition                        | ✓         |
| Live Voice Recognition (whisper.cpp)            | ✓         |
| Local Voice Synthesis                          | ✓         |
| Visual Inference (Vision Models)               | ✓         |
| Natural Language Routing                       | ✓         |
| Image Analysis REST Endpoint                   | ✓         |

## Features

- **Multi-Backend Support**: Seamlessly switch between Ollama (local) and Groq (cloud) backends. More backends will be integrated in future
- **D-Bus Server Integration**: Inter-process communication via D-Bus for system-wide AI assistance
- **MCP (Model Context Protocol) Tools**: Extended AI capabilities with system-level operations including file management, system commands, and real-time information access
- **Browser Automation Workflows**: Save and replay browser automation tasks - record once with AI, replay infinitely without AI
- **Voice Synthesis & Recognition**: Local speech-to-text using Whisper and text-to-speech using Piper with chunked streaming audio
- **Extensible Architecture**: Built with a superclass design for easy extension to new capabilities
- **Memory Management**: Persistent conversation memory with thread-based organization
- **Advanced Thinking**: Sophisticated reasoning and decision-making capabilities
- **Comprehensive Logging**: Integrated logging system for debugging and monitoring
- **Flexible Inference**: Support for custom prompts and message formats
- **RAG Support**: Retrieval-Augmented Generation using ChromaDB for document-based AI interactions

## Supported Backends

### Ollama Backend (`RigelOllama`)

- **Default Model**: `llama3.2`
- **Type**: Local inference
- **Benefits**: Privacy, no API costs, offline capability

### Groq Backend (`RigelGroq`)

- **Default Model**: `llama3-70b-8192`
- **Type**: Cloud-based inference
- **Benefits**: High performance, larger models, no local compute requirements
- **Requirements**: Groq API key

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd RIGEL
```

2. For D-Bus integration, install the system D-Bus configuration:

```bash
sudo bash install_dbus_config.sh
```

This script installs the `rigel-dbus.conf` configuration into `/etc/dbus-1/system.d/` and reloads D-Bus.

3. If you prefer manual setup, create a Python virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate  # On Linux/macOS
# or
.venv\Scripts\activate     # On Windows
pip install -r requirements.txt
```

For PyPI installs, use:

```bash
# Lightweight core package (no bundled large voice binaries/models)
pip install rigel-engine-core

# Core + optional voice asset locator package
pip install "rigel-engine-core[voice-assets]"
```

4. For voice features, install system dependencies:

```bash
# Install Piper TTS (for voice synthesis)
# Download from: https://github.com/rhasspy/piper/releases
# Or install via package manager if available

# Install PulseAudio for audio playback (Ubuntu/Debian)
sudo apt-get install pulseaudio pulseaudio-utils

# Install PulseAudio for audio playback (Fedora/RHEL)
sudo dnf install pulseaudio pulseaudio-utils

# Install SDL2 for live voice recognition with whisper-stream
sudo apt-get install libsdl2-2.0-0   # Ubuntu/Debian
sudo dnf install SDL2                 # Fedora/RHEL
```

5. For Ollama backend, ensure Ollama is installed and running:

```bash
# Install Ollama (if not already installed)
curl -fsSL https://ollama.ai/install.sh | sh

# Pull the default model
ollama pull llama3.2
```

6. For D-Bus functionality (Linux only), ensure system dependencies:

```bash
# Ubuntu/Debian
sudo apt-get install python3-gi python3-gi-cairo gir1.2-gtk-3.0

# Fedora/RHEL
sudo dnf install python3-gobject python3-gobject-cairo gtk3-devel
```

## Quick Start

RIGEL offers two server modes to suit different use cases and environments:

### Docker Compose (Recommended)

Before starting RIGEL, install dependencies and prepare the host environment. If you need Linux D-Bus integration, run the provided D-Bus installer script first:

```bash
sudo bash install_dbus_config.sh
```

Then start RIGEL with Docker Compose:

```bash
docker compose up
```

This will start RIGEL in a consistent containerized environment with sane defaults and easy server selection via `SERVER_TYPE`.

### D-Bus Server (Linux Desktop Integration)

RIGEL's D-Bus server provides system-wide AI assistance with advanced tool capabilities, perfect for Linux desktop integration.

**Best for:**

- Linux desktop environments
- System-wide AI assistance
- Inter-process communication
- Desktop application integration

#### Starting the D-Bus Server

```bash
# Using the main launcher (recommended)
python main.py
# Select option 1

# Or directly
python dbus_server.py
```

### Web Server (HTTP REST API)

RIGEL's web server provides a REST API interface accessible from any HTTP client, with automatic OpenAPI documentation.

**Best for:**

- Cross-platform compatibility
- Remote access
- Web applications
- Mobile app backends
- API integrations

#### Starting the Web Server

```bash
# Using the main launcher (recommended)
python main.py
# Select option 2

# Or directly
python web_server.py
```

The web server will be available at:

- **Main API**: http://localhost:8000
- **Interactive Documentation**: http://localhost:8000/docs
- **OpenAPI Schema**: http://localhost:8000/openapi.json

#### Web Server Endpoints

| Endpoint                   | Method | Auth Required | Description                        |
| -------------------------- | ------ | ------------- | ---------------------------------- |
| `/`                        | GET    | No            | Service information                |
| `/query`                   | POST   | Yes           | Basic inference                    |
| `/query-with-memory`       | POST   | Yes           | Inference with conversation memory |
| `/query-think`             | POST   | Yes           | Advanced thinking capabilities     |
| `/query-with-tools`        | POST   | Yes           | Inference with MCP tools support   |
| `/synthesize-text`         | POST   | Yes           | Convert text to speech             |
| `/list-voices`             | GET    | Yes           | List available voice models        |
| `/set-voice`               | POST   | Yes           | Switch active voice model          |
| `/clone-voice`             | POST   | Yes           | Start voice cloning from MP3 file  |
| `/recognize-audio`         | POST   | Yes           | Transcribe audio file to text      |
| `/live-voice-recognition` | WebSocket | Yes           | Live voice recognition via WebSocket |
| `/license-info`            | GET    | No            | License and copyright information  |
| `/admin/create-key`        | POST   | Admin         | Create new API key                 |
| `/admin/usage/{tenant_id}` | GET    | Admin         | Get usage statistics               |
| `/admin/list-tenants`      | GET    | Admin         | List all tenants                   |

#### Web API Usage Examples

**Note**: All endpoints except `/` and `/license-info` require authentication via `X-API-Key` header.

```bash
# Basic query
curl -X POST "http://localhost:8000/query" \
     -H "Content-Type: application/json" \
     -H "X-API-Key: rigel_your_api_key_here" \
     -d '{"query": "Hello RIGEL!"}'

# Query with memory
curl -X POST "http://localhost:8000/query-with-memory" \
     -H "Content-Type: application/json" \
     -H "X-API-Key: rigel_your_api_key_here" \
     -d '{"query": "My name is Alice", "id": "user123"}'

# Query with tools
curl -X POST "http://localhost:8000/query-with-tools" \
     -H "Content-Type: application/json" \
     -H "X-API-Key: rigel_your_api_key_here" \
     -d '{"query": "What time is it and list files in current directory?"}'

# Text synthesis
curl -X POST "http://localhost:8000/synthesize-text" \
     -H "Content-Type: application/json" \
     -H "X-API-Key: rigel_your_api_key_here" \
     -d '{"text": "Hello, this is RIGEL speaking!", "mode": "chunk"}'

# Audio recognition
curl -X POST "http://localhost:8000/recognize-audio" \
     -H "X-API-Key: rigel_your_api_key_here" \
     -F "audio_file=@audio.wav" \
     -F "model=tiny"

# Live voice recognition via WebSocket (JavaScript example in browser console or Node.js)
# const ws = new WebSocket("ws://localhost:8000/live-voice-recognition?api_key=rigel_your_key");
# ws.onmessage = (e) => console.log(JSON.parse(e.data));
# ws.send(audioChunk);  // Send binary WAV audio frames

# License information (no auth required)
curl http://localhost:8000/license-info
```

Both servers support the same core functionality but with different interfaces. Choose the one that best fits your use case.

#### Starting the MCP Server on host via systemd (recommended)

Run the host startup service that starts the MCP tools server (port 8001) and the main Docker `rigel-server` container.

```bash
sudo cp scripts/rigel-tools.service /etc/systemd/system/rigel-tools.service
sudo systemctl daemon-reload
sudo systemctl enable --now rigel-tools.service
sudo systemctl status rigel-tools.service
```

This service executes `scripts/host-up.sh` (requires root / sudo) and ensures:
- built-in `core/mcp/rigel_tools_server.py` runs on host
- `docker compose up rigel-server` starts host service, not containerized tools server

> Note: For Linux D-Bus integration, run `sudo bash install_dbus_config.sh` before starting RIGEL.

> Note: For Linux D-Bus integration, run `sudo bash install_dbus_config.sh` before starting RIGEL.
> Note: The MCP server is now started separately from the main RIGEL process. Make sure the MCP server is running before you start the web/D-Bus server.

- To start the MCP server: `python core/mcp/rigel_tools_server.py

For debugging or standalone use, you can still start the built-in MCP server manually:

```bash
cd core/mcp/
python rigel_tools_server.py
```

#### Configuring MCP Servers

Before starting the D-Bus server, you can configure custom MCP servers by editing `server.py`. The file includes commented examples showing how to:

- Configure the built-in "rigel tools" server (SSE transport)
- Add external MCP servers like "python-toolbox" (STDIO transport)
- Add remote MCP servers like "floo" (Streamable HTTP transport)
- Set up environment variables and command-line arguments

To enable MCP functionality:

1. **Edit `server.py`** and uncomment the `default_mcp` configuration
2. **Modify paths and settings** to match your environment
3. **Start any external MCP servers** if using STDIO transport
4. **Run the RIGEL server** with your MCP configuration

If no MCP servers are configured, RIGEL will display a helpful message with setup instructions.

#### Using the D-Bus Service

```python
from pydbus import SessionBus

bus = SessionBus()
service = bus.get("com.rigel.RigelService")

# Basic query
response = service.Query("Hello RIGEL!")
print(response)

# Query with memory (remembers conversation context)
response = service.QueryWithMemory("My name is Alice", "user123")
follow_up = service.QueryWithMemory("What's my name?", "user123")

# Advanced thinking capabilities
response = service.QueryThink("How should I approach solving this complex problem?")

# Query with MCP tools (file operations, system commands, etc.)
response = service.QueryWithTools("What time is it and list the files in the current directory?")
response = service.QueryWithTools("Read the README.md file and summarize its contents")
response = service.QueryWithTools("Check the system uptime and current user")

# Voice synthesis and recognition
response = service.SynthesizeText("Hello, this is RIGEL speaking!", "chunk", "knight")
transcription = service.RecognizeAudio("/path/to/audio.wav", "tiny")
```

## Browser Automation Workflows

RIGEL includes a powerful workflow system that allows you to save and replay browser automation tasks. Create a workflow once with the AI agent, then replay it unlimited times without needing AI processing.

### Quick Start

```bash
# List all saved workflows
python test_browser_agent_direct.py --list

# Run a task with AI and save as workflow
python test_browser_agent_direct.py --save "Workflow Name" "your task description"

# Replay a saved workflow (no AI needed!)
python test_browser_agent_direct.py --replay "Workflow Name"

# Or use the convenience script
./workflow.sh list
./workflow.sh save "YouTube Search" "go to youtube.com and search for AI"
./workflow.sh replay "YouTube Search"
```

### Key Benefits

- **⚡ Speed**: Replay workflows in seconds vs minutes with AI
- **💰 Cost**: Zero API calls during replay
- **🎯 Reliability**: Exact same steps every time
- **📤 Shareable**: Export workflows as JSON files
- **🔄 Reusable**: Perfect for repetitive tasks

### Use Cases

1. **Daily Tasks**: Automate repetitive browser operations
2. **Testing**: Create test scenarios and run them repeatedly
3. **Monitoring**: Check website status or data periodically
4. **Data Collection**: Gather information on a schedule

### Example Workflow Creation

```bash
# Create a workflow for searching YouTube
python test_browser_agent_direct.py --save "YouTube Search" \
  "go to youtube.com and search for 'AI tutorials'"

# The AI agent will:
# 1. Navigate to YouTube
# 2. Find and click the search box
# 3. Type the search query
# 4. Submit the search
# 5. Save all steps as a reusable workflow
```

### Replaying Workflows

```bash
# Replay with visible browser
python test_browser_agent_direct.py --replay "YouTube Search"

# Replay in headless mode (faster, no window)
python test_browser_agent_direct.py --replay "YouTube Search" --headless

# Or use the shell script
./workflow.sh replay "YouTube Search"
./workflow.sh replay-headless "YouTube Search"
```

### Workflow Management

Workflows are stored as JSON files in the `workflows/` directory:

```bash
workflows/
├── README.md                       # Technical documentation
├── Example_YouTube_Search.json     # Example workflow
└── Your_Workflow_Name.json         # Your saved workflows
```

For detailed usage, see [WORKFLOW_GUIDE.md](WORKFLOW_GUIDE.md)

## Voice Features

RIGEL includes comprehensive voice capabilities for both speech synthesis and recognition, enabling natural voice interactions with your AI assistant.

### Voice Synthesis (Text-to-Speech)

RIGEL uses Piper TTS for high-quality, local voice synthesis with multiple modes:

#### Synthesis Modes

- **Chunk Mode**: Processes text in chunks (sentences) for streaming audio playback
- **Linear Mode**: Processes entire text as a single unit

#### Using Voice Synthesis

```python
from pydbus import SessionBus

bus = SessionBus()
service = bus.get("com.rigel.RigelService")

# Chunk mode for streaming (recommended for longer texts)
result = service.SynthesizeText("Hello, this is RIGEL speaking. I can help you with various tasks.", "chunk", "knight")

# Linear mode for simple, quick synthesis
result = service.SynthesizeText("Welcome to RIGEL!", "linear", "knight")
```

#### Direct Python Usage

```python
from core.synth_n_recog import Synthesizer

# Initialize synthesizer
synthesizer = Synthesizer(mode="chunk")

# Synthesize and play text
synthesizer.synthesize("Hello, this is RIGEL speaking!")

# Switch modes
synthesizer.mode = "linear"
synthesizer.synthesize("Quick announcement!")
```

### Voice Model Selection

RIGEL supports multiple Piper TTS voice models. Available models are stored in `core/synthesis_assets/` as `.onnx` files. You can switch voices at runtime via environment variable, API, or DBus.

#### Setting the Default Voice via Environment Variable

```bash
# In .env or environment
VOICE=knight    # Options: knight, hal, jarvis-medium
```

#### Switching Voices via API

```bash
# List available voices
curl -X GET "http://localhost:8000/list-voices" \
     -H "X-API-Key: rigel_your_api_key_here"

# Switch to a different voice
curl -X POST "http://localhost:8000/set-voice" \
     -H "Content-Type: application/json" \
     -H "X-API-Key: rigel_your_api_key_here" \
     -d '{"voice": "hal"}'

# Synthesize with a specific voice (overrides default)
curl -X POST "http://localhost:8000/synthesize-text" \
     -H "Content-Type: application/json" \
     -H "X-API-Key: rigel_your_api_key_here" \
     -d '{"text": "Hello world", "mode": "chunk", "voice": "jarvis-medium"}'
```

#### Switching Voices via D-Bus

```python
from pydbus import SessionBus

bus = SessionBus()
service = bus.get("com.rigel.RigelService")

# List available voices
print(service.ListVoices())

# Switch voice
service.SetVoice("hal")

# Synthesize with a specific voice
service.SynthesizeText("Hello world", "chunk", "jarvis-medium")
```

#### Direct Python Usage

```python
from core.synth_n_recog import Synthesizer

# Initialize with a specific voice
synth = Synthesizer(mode="chunk", voice="hal")

# Switch voice at runtime
synth.set_voice("jarvis-medium")

# List all available voices
voices = Synthesizer.list_available_voices()
print(voices)  # ['hal', 'jarvis-medium', 'knight']
```

### Voice Cloning

RIGEL includes an automated voice cloning pipeline that converts MP3 voice clips into a Piper-compatible training dataset. The pipeline:

1. Converts MP3 to WAV segments (split on silence or into 15-second chunks)
2. Transcribes each segment with Whisper
3. Generates a Piper-compatible `metadata.csv` file
4. Optionally preprocesses the dataset for Piper training

The resulting dataset is placed in `core/synthesis_assets/VoiceCloning/dataset/{voice_name}/`. After the dataset is prepared, run the Piper training pipeline (see the `piper_multilingual_training_notebook.ipynb` notebook in the `VoiceCloning/` directory) to produce the `.onnx` model file. Place the resulting `.onnx` and `.json` files in `core/synthesis_assets/` to make the cloned voice available for selection.

#### Cloning via API

```bash
curl -X POST "http://localhost:8000/clone-voice" \
     -H "Content-Type: application/json" \
     -H "X-API-Key: rigel_your_api_key_here" \
     -d '{"mp3_path": "/path/to/voice_sample.mp3", "voice_name": "myvoice", "language": "English (U.S.)"}'
```

#### Cloning via D-Bus

```python
service.CloneVoice("/path/to/voice_sample.mp3", "myvoice", "English (U.S.)")
```

#### Cloning via Python

```python
from core.synth_n_recog import clone_voice

result = clone_voice("/path/to/voice_sample.mp3", "myvoice", language="English (U.S.)")
print(result)
# {"status": "started", "message": "...", "pid": 12345, ...}
```

> **Note:** Voice cloning runs asynchronously as a background subprocess. The `.onnx` model file is not produced automatically — the dataset preparation is the first step. Full model training requires the Piper training environment with GPU support.

### Voice Recognition (Speech-to-Text)

RIGEL uses OpenAI Whisper for accurate, local speech recognition supporting multiple model sizes:

#### Available Models

- **tiny**: Fastest, good for real-time processing
- **base**: Balanced speed and accuracy
- **small**: Better accuracy, slower processing
- **medium**: High accuracy for most use cases
- **large**: Best accuracy, slowest processing

#### Using Voice Recognition

```python
from pydbus import SessionBus

bus = SessionBus()
service = bus.get("com.rigel.RigelService")

# Transcribe audio file
transcription = service.RecognizeAudio("/path/to/audio.wav", "tiny")
print(f"Transcription: {transcription}")

# Use different model for better accuracy
transcription = service.RecognizeAudio("/path/to/audio.wav", "base")
```

#### Direct Python Usage

```python
from core.synth_n_recog import Recognizer

# Initialize recognizer with desired model
recognizer = Recognizer(model="tiny")

# Transcribe audio file
transcription = recognizer.transcribe("/path/to/audio.wav")
print(f"Transcription: {transcription}")
```

### Live Voice Recognition (whisper.cpp Streaming)

RIGEL includes a live voice recognition mode powered by **whisper.cpp** (`whisper-stream` binary), enabling real-time audio capture and transcription with lower latency than the Python Whisper backend.

#### Available Models (ggml format)

Pre-bundled models in `core/whisper_live/models/`:
- **tiny.en** (75 MB) - Fastest, English-only (default)
- **base.en** (142 MB) - Balanced speed/accuracy, English-only
- **small.en** (466 MB) - Better accuracy, English-only

#### Using Live Voice Recognition (D-Bus)

Live voice recognition streams transcription results via **DBus signals**. Call `LiveVoiceRecognition("start", ...)` to begin capture, then subscribe to `TranscriptionUpdate` signals to receive each line in real time.

```python
from pydbus import SessionBus
import json
from gi.repository import GLib

bus = SessionBus()
service = bus.get("com.rigel.RigelService")

# Subscribe to live transcription signals
def on_transcription(text):
    print(f"[LIVE] {text}")

service.TranscriptionUpdate.connect(on_transcription)

# Start live capture from default audio device
result = service.LiveVoiceRecognition("start", json.dumps({
    "model": "tiny.en",
    "capture_device": -1,
    "threads": 8,
    "step": 500,
    "length": 5000
}))
print(result)  # {"status": "started", "model": "tiny.en", ...}

# ... transcription lines arrive via on_transcription callback ...

# Check status
status = service.LiveVoiceRecognition("status", "{}")

# Stop capture
result = service.LiveVoiceRecognition("stop", "{}")

# Transcribe a file with whisper.cpp
result = service.LiveVoiceRecognition("transcribe_file", json.dumps({
    "model": "tiny.en",
    "file_path": "/path/to/audio.wav"
}))
print(result)  # {"status": "completed", "transcription": "..."}
```

#### Using Live Voice Recognition (WebSocket)

```javascript
// Connect with API key
const ws = new WebSocket("ws://localhost:8000/live-voice-recognition?api_key=rigel_your_key");

// Receive server messages
ws.onmessage = (event) => {
    const msg = JSON.parse(event.data);
    if (msg.type === "transcription" || msg.type === "done") {
        console.log("Transcription:", msg.text);
    }
};

// Send binary audio chunks (WAV format, 16kHz mono 16-bit)
ws.send(audioChunk);  // Binary WebSocket frame

// Request interim transcription
ws.send(JSON.stringify({ command: "transcribe" }));

// Update config
ws.send(JSON.stringify({ command: "config", model: "tiny.en", threads: 8 }));

// Reset audio buffer
ws.send(JSON.stringify({ command: "reset" }));

// Close connection to get final transcription
ws.close();
```

### Voice Requirements

#### System Dependencies

```bash
# Install Piper TTS
# Download from: https://github.com/rhasspy/piper/releases
# Ensure 'piper' command is available in PATH

# Install PulseAudio for audio playback
sudo apt-get install pulseaudio pulseaudio-utils  # Ubuntu/Debian
sudo dnf install pulseaudio pulseaudio-utils      # Fedora/RHEL

# Install SDL2 for live voice recognition (whisper-stream audio capture)
sudo apt-get install libsdl2-2.0-0   # Ubuntu/Debian
sudo dnf install SDL2                 # Fedora/RHEL
```

#### Python Dependencies

Voice features require additional dependencies included in `requirements.txt`:

- `openai-whisper`: For speech recognition
- `torch`, `torchaudio`, `torchvision`: PyTorch dependencies for Whisper

#### Voice Models

- **Piper Models**: `.onnx` voice models stored in `core/synthesis_assets/`. Default: `knight.onnx`. Set `VOICE` env var to select a different model (e.g. `VOICE=hal`).
- **Whisper Models (Python)**: Downloaded automatically when first used
- **Whisper.cpp Models (ggml)**: Pre-bundled in `core/whisper_live/models/` for live recognition

### D-Bus Voice Endpoints

#### `SynthesizeText(text: str, mode: str, voice: str) -> str`

- **Description**: Converts text to speech with specified synthesis mode and optional voice override
- **Parameters**:
  - `text` - The text to synthesize
  - `mode` - Synthesis mode: "chunk" or "linear"
  - `voice` - (Optional) Voice model name to use (e.g. "knight", "hal"). Empty string uses default.
- **Returns**: Status message indicating synthesis queued
- **Use Case**: Voice output for AI responses, notifications, accessibility

#### `ListVoices() -> str`

- **Description**: Returns a JSON string with available voice model names and the currently active voice
- **Returns**: JSON string: `{"voices": ["hal", "jarvis-medium", "knight"], "current": "knight"}`
- **Use Case**: Discover available TTS voices, check current voice

#### `SetVoice(voice_name: str) -> str`

- **Description**: Switch the active voice synthesis model
- **Parameters**:
  - `voice_name` - Name of the voice model (e.g. "hal", "knight")
- **Returns**: Status message confirming voice change
- **Use Case**: Change TTS voice at runtime without restarting

#### `CloneVoice(mp3_path: str, voice_name: str, language: str) -> str`

- **Description**: Start the voice cloning pipeline from an MP3 file. Runs asynchronously — returns immediately with task status.
- **Parameters**:
  - `mp3_path` - Path to the source MP3 voice sample
  - `voice_name` - Name for the cloned voice
  - `language` - Language code (e.g. "English (U.S.)")
- **Returns**: JSON string with status, PID, and output directory
- **Use Case**: Create custom voice models from voice samples

#### `RecognizeAudio(audio_file_path: str, model: str) -> str`

- **Description**: Transcribes audio file to text using Whisper
- **Parameters**:
  - `audio_file_path` - Path to audio file (WAV, MP3, etc.)
  - `model` - Whisper model size: "tiny", "base", "small", "medium", "large"
- **Returns**: Transcribed text from audio
- **Use Case**: Voice input processing, audio transcription, accessibility

#### `LiveVoiceRecognition(action: str, config_json: str) -> str`

- **Description**: Start/stop/check live voice recognition using whisper.cpp streaming. Results are streamed via the **`TranscriptionUpdate`** signal — subscribe to `com.rigel.RigelService.TranscriptionUpdate` to receive live transcription lines.
- **Parameters**:
  - `action` - One of: `"start"`, `"stop"`, `"status"`, `"transcribe_file"`
  - `config_json` - JSON string with config:
    - For `start`: `{"model": "tiny.en", "capture_device": -1, "threads": 8, "step": 500, "length": 5000}`
    - For `transcribe_file`: `{"model": "tiny.en", "file_path": "/path/to/audio.wav"}`
- **Returns**: JSON string with status/results (start/stop return immediately; transcription lines arrive via signal)
- **Signal**: `TranscriptionUpdate(s: text)` — emitted for each transcription line from whisper-stream
- **Use Case**: Real-time voice transcription from microphone, low-latency audio processing

### Subscribing to Live Transcription via DBus Signals

Live voice recognition streams results through DBus signals. Once `LiveVoiceRecognition("start", ...)` is called, each transcribed line is emitted as a `TranscriptionUpdate` signal. Clients subscribe to this signal to receive transcription in real time.

#### Python Client Example

```python
from pydbus import SessionBus
from gi.repository import GLib
import json

bus = SessionBus()
service = bus.get("com.rigel.RigelService")

# Track accumulated transcription
transcription_lines = []

def on_transcription(text):
    """Called in real time for each transcribed line."""
    transcription_lines.append(text)
    print(f"\r> {text}", flush=True)

# Subscribe to the signal BEFORE starting capture
service.TranscriptionUpdate.connect(on_transcription)
print("Subscribed to TranscriptionUpdate signal")

# Start live capture
result = service.LiveVoiceRecognition("start", json.dumps({
    "model": "tiny.en",
    "capture_device": -1,
    "threads": 8,
    "step": 500,
    "length": 5000
}))
print(f"Capture started: {result}")

# Keep the event loop running to receive signals
try:
    loop = GLib.MainLoop()
    loop.run()
except KeyboardInterrupt:
    # Stop capture on Ctrl+C
    service.LiveVoiceRecognition("stop", "{}")
    print("\n\nFull transcription:")
    print(" ".join(transcription_lines))
```

#### Shell / CLI Test

```bash
# Monitor live transcription from the command line
dbus-monitor --session "interface='com.rigel.RigelService',member='TranscriptionUpdate'"

# In another terminal, start capture:
dbus-send --session --print-reply \
  --dest=com.rigel.RigelService \
  /com/rigel/RigelService \
  com.rigel.RigelService.LiveVoiceRecognition \
  string:"start" string:'{"model":"tiny.en"}'
```

#### Signal Reference

| Signal                   | Argument | Description                          |
| ------------------------ | -------- | ------------------------------------ |
| `TranscriptionUpdate`    | `s` text | A transcribed line from live capture |

The signal is emitted on the `com.rigel.RigelService` interface. Connect your handler **before** calling `start` to avoid missing early transcription lines.

### Basic Usage with Ollama

```python
from core.rigel import RigelOllama

# Initialize RIGEL with Ollama backend
rigel = RigelOllama(model_name="llama3.2")

# Define your messages
messages = [
    ("system", "You are RIGEL, a helpful assistant"),
    ("human", "Hello! How can you help me today?"),
]

# Get response
response = rigel.inference(messages=messages)
print(response.content)
```

### Basic Usage with Groq

```python
from core.rigel import RigelGroq
import os

# Set your Groq API key
os.environ["GROQ_API_KEY"] = "your-groq-api-key-here"

# Initialize RIGEL with Groq backend
rigel = RigelGroq(model_name="llama3-70b-8192")

# Define your messages
messages = [
    ("system", "You are RIGEL, a helpful assistant"),
    ("human", "What's the weather like today?"),
]

# Get response
response = rigel.inference(messages=messages)
print(response.content)
```

### Usage with Memory

```python
from core.rigel import RigelOllama

# Initialize RIGEL with Ollama backend
rigel = RigelOllama(model_name="llama3.2")

# Define your messages with memory support
messages = [
    ("human", "My name is John. Remember this!"),
]

# Get response with memory
response = rigel.inference_with_memory(messages=messages, thread_id="conversation1")
print(response.content)

# Continue conversation - RIGEL will remember previous context
follow_up = [
    ("human", "What's my name?"),
]

response2 = rigel.inference_with_memory(messages=follow_up, thread_id="conversation1")
print(response2.content)  # Should remember the name is John

# Get conversation history
history = rigel.get_conversation_history(thread_id="conversation1")
print(f"Conversation has {len(history)} messages")

# Clear memory when needed
rigel.clear_memory(thread_id="conversation1")
```

### Visual Inference

RIGEL supports visual inference with vision-capable models, allowing you to analyze images and ask questions about them.

#### Supported Vision Models

- **Ollama**: `llava`, `llava-llama3`, `bakllava`, `moondream`
- **Groq**: `llama-3.2-90b-vision-preview`, `llama-3.2-11b-vision-preview`

#### Basic Visual Inference

```python
from core.rigel import RigelOllama, RigelGroq

# Using Ollama with a vision model
rigel = RigelOllama(model_name="llava")

# Analyze a local image
response = rigel.visual_inference(
    prompt="What's in this image?",
    image_source="/path/to/image.jpg"
)
print(response.content)

# Analyze an image from URL
response = rigel.visual_inference(
    prompt="Describe what you see",
    image_source="https://example.com/image.png"
)
print(response.content)

# Analyze multiple images
response = rigel.visual_inference(
    prompt="Compare these two images",
    image_source=["/path/to/image1.jpg", "/path/to/image2.jpg"]
)
print(response.content)
```

#### Visual Inference with Groq

```python
import os
os.environ["GROQ_API_KEY"] = "your-groq-api-key"

rigel = RigelGroq(model_name="llama-3.2-11b-vision-preview")

response = rigel.visual_inference(
    prompt="Analyze this diagram and explain what it shows",
    image_source="/path/to/diagram.png",
    detail="high"  # Use high detail for complex images
)
print(response.content)
```

#### Visual Inference with Memory

```python
import asyncio
from core.rigel import RigelOllama

rigel = RigelOllama(model_name="llava")

async def analyze_with_context():
    # First analysis
    response1 = await rigel.visual_inference_with_memory(
        prompt="What objects do you see in this image?",
        image_source="/path/to/image.jpg",
        thread_id="visual_chat"
    )
    print(response1.content)
    
    # Follow-up question (remembers context)
    response2 = await rigel.visual_inference_with_memory(
        prompt="What colors are those objects?",
        image_source="/path/to/image.jpg",
        thread_id="visual_chat"
    )
    print(response2.content)

asyncio.run(analyze_with_context())
```

#### Image Source Options

The `image_source` parameter accepts:
- **Local file path**: `"/path/to/image.jpg"`
- **URL**: `"https://example.com/image.png"`
- **Raw bytes**: `image_bytes`
- **List of any combination**: `["/path/to/img1.jpg", "https://example.com/img2.png"]`

#### Detail Levels

The `detail` parameter controls image analysis depth:
- `"auto"` (default): Let the model decide
- `"low"`: Faster processing, less detail
- `"high"`: More thorough analysis, slower

## Project Structure

```
RIGEL_SERVICE/
├── core/
│   ├── rigel.py          # Main RIGEL engine classes
│   ├── logger.py         # Logging utilities
│   ├── rdb.py            # RAG database functionality
│   ├── synth_n_recog.py  # Voice synthesis and recognition
│   ├── whisper_live/     # whisper.cpp binaries and models for live voice recog
│   │   ├── whisper-stream  # Real-time audio capture and transcription
│   │   ├── whisper-cli     # Command-line transcription
│   │   ├── lib/            # Shared libraries (libwhisper, libggml, etc.)
│   │   └── models/         # ggml format models (tiny.en, base.en, small.en)
│   ├── mcp/              # MCP (Model Context Protocol) tools
│   │   └── rigel_tools_server.py  # MCP server implementation
│   ├── synthesis_assets/ # Voice synthesis models
│   │   ├── knight.onnx             # Piper TTS model (default)
│   │   ├── knight.onnx.json        # Model configuration
│   │   ├── hal.onnx                # Piper TTS model
│   │   ├── hal.onnx.json           # Model configuration
│   │   ├── jarvis-medium.onnx      # Piper TTS model
│   │   ├── jarvis-medium.onnx.json # Model configuration
│   │   └── VoiceCloning/           # Voice cloning pipeline
│   │       ├── piper_mp3_dataset.py            # MP3 → dataset automation
│   │       └── piper_multilingual_training_notebook.ipynb  # Training notebook
│   └── *.log             # Log files
├── server.py             # D-Bus server implementation
├── demo_client.py        # Example D-Bus client with voice features
├── test_voice_features.py # Voice features test suite
├── requirements.txt      # Python dependencies
├── README.md            # This file
├── CHANGELOG.md         # Version history and changes
├── VOICE_SETUP.md       # Voice features setup guide
├── LICENSE              # AGPL-3.0 license
├── Prototyping/          # Experimental features
├── Research/             # Research and documentation
│   ├── client.py         # Example D-Bus client
│   └── dbus_test.py      # D-Bus testing utilities
└── assets/              # Project assets
    ├── rigel_logo.png    # RIGEL logo
    └── RIGEL_No_text.svg # RIGEL logo without text
```

## API Reference

### Core Classes

#### `Rigel` (Base Class)

The superclass for all RIGEL implementations.

**Methods:**

- `inference(messages: list, model: str = None)` - Perform inference with given messages
- `inference_with_memory(messages: list, model: str = None, thread_id: str = "default")` - Perform inference with conversation memory
- `get_conversation_history(thread_id: str = "default")` - Retrieve conversation history for a thread
- `clear_memory(thread_id: str = "default")` - Clear memory for a specific conversation thread
- `think(think_message, model: str = None)` - Advanced thinking capabilities
- `decision(decision_message, model: str = None)` - [TODO] Decision-making capabilities

#### `RigelOllama`

RIGEL implementation using Ollama backend.

**Constructor:**

- `RigelOllama(model_name: str = "llama3.2")`

#### `RigelGroq`

RIGEL implementation using Groq backend.

**Constructor:**

- `RigelGroq(model_name: str = "llama3-70b-8192", temp: float = 0.7)`

#### `Synthesizer`

Voice synthesis class for text-to-speech conversion.

**Constructor:**

- `Synthesizer(mode: str = "chunk")`

**Methods:**

- `synthesize(text: str)` - Convert text to speech and play audio

**Modes:**

- `chunk` - Process text in sentence chunks for streaming playback
- `linear` - Process entire text as single unit

#### `Recognizer`

Voice recognition class for speech-to-text conversion.

**Constructor:**

- `Recognizer(model: str = "tiny")`

**Methods:**

- `transcribe(file_path: str) -> str` - Transcribe audio file to text

**Models:**

- `tiny`, `base`, `small`, `medium`, `large` - Whisper model sizes

## Message Format

Messages should be provided as a list of tuples in the following format:

```python
messages = [
    ("system", "System prompt here"),
    ("human", "User message here"),
    ("assistant", "Assistant response here"),  # Optional
]
```

## RAG (Retrieval-Augmented Generation)

RIGEL includes basic RAG functionality using ChromaDB:

### Using RAG

```python
from core.rdb import DBConn

# Initialize database connection
db = DBConn()

# Load data from PDF
db.load_data_from_pdf_path("path/to/document.pdf")

# Load data from text file
db.load_data_from_txt_path("path/to/document.txt")

# Perform similarity search
results = db.run_similar_serch("your search query")
print(results)
```

## MCP (Model Context Protocol) Tools

RIGEL includes comprehensive MCP support that significantly extends the AI's capabilities with real-world system operations. The MCP server provides a secure bridge between the AI and your system, enabling file operations, command execution, and system information retrieval.

### Key MCP Capabilities

#### 🛠️ System Operations

- **Real-time Information**: Get current time, system information, and user environment details
- **Command Execution**: Safely execute shell commands with output capture
- **Process Management**: Monitor and interact with system processes

#### 📁 File Management

- **File I/O**: Read from and write to any accessible file on the system
- **Directory Navigation**: List and explore directory structures
- **Content Analysis**: AI can analyze file contents and provide insights

#### 🔧 Advanced Features

- **Secure Execution**: All operations run within controlled boundaries
- **Error Handling**: Robust error reporting and recovery mechanisms
- **Real-time Integration**: Seamless integration with AI reasoning

### MCP Server Configuration

RIGEL supports multiple MCP servers through the `MultiServerMCPClient`. You can configure custom MCP servers in `server.py` before initialization.

#### Built-in MCP Server

RIGEL includes a built-in MCP server with essential system tools. This server must be started separately from the main RIGEL process.

```bash
# Start the built-in MCP server manually (for debugging)
python core/mcp/rigel_tools_server.py
```

#### Configuring Custom MCP Servers

To add custom MCP servers, edit the `server.py` file and uncomment/modify the MCP configuration:

```python
# Example MCP server configuration in server.py
default_mcp = MultiServerMCPClient(
    {
        "rigel tools": {
            "url": "http://localhost:8001/sse",
            "transport": "sse",
        },
        "python-toolbox": {
            "command": "/path/to/your/mcp_server/.venv/bin/python",
            "args": [
                "-m",
                "mcp_server_package",
                "--workspace",
                "/path/to/workspace"
            ],
            "env": {
                "PYTHONPATH": "/path/to/your/mcp_server/src",
                "PATH": "/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin",
                "VIRTUAL_ENV": "/path/to/your/mcp_server/.venv",
                "PYTHONHOME": ""
            },
            "transport": "stdio"
        },
        "floo": {
            "url": "https://api.getfloo.com/mcp",
            "transport": "streamable_http",
            "headers": {
                "Authorization": "Bearer <your FLOO_KEY>"
            }
        }
    },
)
```

[Floo](https://getfloo.com/docs/guides/mcp) is a remote MCP server that lets your agent build and run production web apps: hosting, Postgres, auth, scheduled jobs and storage, managed through MCP. The same entry is included as a commented example in `dbus_server.py`, where the header is read from the `FLOO_KEY` environment variable. Set `FLOO_KEY` to your Floo API key (in the environment or `.env`), uncomment the entry, and restart RIGEL: the agent can then create and deploy apps, inspect logs, and set environment variables on Floo through `QueryWithTools`.

#### MCP Transport Types

RIGEL supports three MCP transport methods:

- **SSE (Server-Sent Events)**: For HTTP-based MCP servers

  ```python
  "transport": "sse",
  "url": "http://localhost:8001/sse"
  ```

- **STDIO**: For process-based MCP servers
  ```python
  "transport": "stdio",
  "command": "/path/to/executable",
  "args": ["arg1", "arg2"]
  ```

- **Streamable HTTP**: For remote HTTP MCP servers, with optional headers such as an API-key bearer token
  ```python
  "transport": "streamable_http",
  "url": "https://api.getfloo.com/mcp",
  "headers": {"Authorization": "Bearer <your FLOO_KEY>"}
  ```

#### MCP Server Network Configuration

The built-in MCP server runs on **port 8001** by default using Server-Sent Events (SSE) transport:

```python
# Default configuration in server.py
"rigel tools": {
    "url": "http://localhost:8001/sse",
    "transport": "sse",
}
```

To change the port, modify both:

1. **`core/mcp/rigel_tools_server.py`**: Update the `port=8001` parameter in `FastMCP()`
2. **`server.py`**: Update the URL in the MCP client configuration

#### Adding Your Own MCP Server

1. **Create your MCP server** following the MCP specification
2. **Edit `server.py`** and add your server to the `MultiServerMCPClient` configuration
3. **Set `default_mcp`** to your configuration instead of `None`
4. **Restart the RIGEL service** to load the new configuration

If no MCP servers are configured (`default_mcp = None`), RIGEL will display a warning message suggesting you configure MCP servers for enhanced functionality.

#### MCP Troubleshooting

**Common Issues:**

1. **"MCP server connection failed"**

   - Ensure the MCP server is running before starting RIGEL
   - Check that port 8001 is available and not blocked by firewall
   - Verify the URL in the configuration matches the server

2. **"QueryWithTools times out"**

   - Commands have a 30-second timeout for safety
   - Check if the requested operation is resource-intensive
   - Verify system commands are valid and accessible

3. **"Permission denied" errors**

   - MCP tools respect system file permissions
   - Ensure RIGEL has appropriate access to requested files/directories
   - Check user permissions for system commands

4. **MCP tools not available**
   - Verify `default_mcp` is properly configured in `server.py`
   - Ensure MCP dependencies are installed: `pip install langchain_mcp_adapters`
   - Check that the MCP server started successfully

### Available MCP Tools
> Most of the tools are built to work with KDE Plasma desktop. But you can add custom tools here.
The built-in RIGEL MCP server (`core/mcp/rigel_tools_server.py`) provides the following tools:

#### System Operations

- **`current_time()`** - Get current system date and time in YYYY-MM-DD HH:MM:SS format
- **`get_system_info()`** - Retrieve comprehensive system information including:
  - Current working directory
  - Current user name
  - Home directory path
  - Default shell
  - Python version
- **`run_system_command(command)`** - Execute shell commands safely with output capture
  - 30-second timeout for safety
  - Returns both stdout and stderr
  - Captures exit codes for error handling
- **`send_dbus_notification(title, message)`** - Send a desktop notification through D-Bus

#### File and Directory Operations

- **`read_file(file_path)`** - Read contents of any accessible file
  - Supports UTF-8 encoding
  - Returns full file contents or error message
- **`write_file(file_path, content)`** - Write content to files
  - Creates files if they don't exist
  - UTF-8 encoding support
  - Returns success confirmation or error details
- **`list_directory(directory_path=".")`** - List directory contents with visual indicators
  - 📁 for directories (with trailing slash)
  - 📄 for files
  - Defaults to current directory if no path provided
  - Sorted alphabetically for consistent output

#### Connectivity and System Status

- **`list_usb_devices()`** - Enumerate currently connected USB devices
- **`network_status()`** - Report the current network connectivity status
- **`system_specs()`** - Provide extended system specifications and hardware details

#### UI and Desktop Control

- **`set_volume(level)`** / **`get_volume()`** - Manage system volume
- **`set_brightness(level)`** - Adjust screen brightness
- **`toggle_night_color()`** - Toggle night color mode
- **`toggle_do_not_disturb()`** - Toggle Do Not Disturb mode
- **`toggle_wifi()`** / **`toggle_bluetooth()`** - Toggle wireless interfaces
- **`open_system_settings()`** - Open system settings or control panel
- **`get_display_info()`** - Retrieve display and monitor information
- **`set_display_resolution(width, height)`** - Change display resolution
- **`set_screen_timeout(seconds)`** - Adjust screen timeout settings

#### Application and Window Management

- **`list_running_apps()`** - List active applications
- **`open_app(app_name)`** - Launch an application by name
- **`close_app_by_name(app_name)`** - Close an application window by process name
- **`close_window_by_title(title)`** - Close windows matching the given title
- **`focus_window(title)`** - Focus a window by title
- **`switch_virtual_desktop(index)`** - Switch virtual desktops
- **`lock_screen()`** - Lock the current screen session

#### Clipboard and Media

- **`get_clipboard_content()`** - Read clipboard contents
- **`set_clipboard_content(content)`** - Write content to the clipboard
- **`take_screenshot(output_path)`** - Capture a screenshot and save to a file
- **`run_krunner(query)`** - Execute a KDE Krunner query
- **`media_control(action)`** - Control media playback actions
- **`get_media_playback_info()`** - Get current media playback status

#### Network and Device Interaction

- **`get_battery_status()`** - Report battery and power status
- **`get_wifi_networks()`** - List available Wi-Fi networks
- **`connect_wifi(ssid, password)`** - Connect to a Wi-Fi network

#### Advanced Device and ACI Integration

> NOTE: ACI - Stands for `Auxiliary Compute Interface`. Basically these tools use KDE Connect to communicate with android devices

- **`ztos_aci_list_devices()`** - List ACI devices
- **`ztos_aci_send_sms(number, message)`** - Send an SMS via ACI device
- **`ztos_aci_send_notification(device_id, message)`** - Send an ACI notification
- **`ztos_aci_ring_device(device_id)`** - Ring a connected ACI device
- **`ztos_aci_send_file(device_id, file_path)`** - Send a file to an ACI device
- **`ztos_aci_share_url(device_id, url)`** - Share a URL to an ACI device
- **`ztos_aci_get_device_info(device_id)`** - Retrieve ACI device information
- **`ztos_aci_run_command(device_id, command)`** - Execute a command on an ACI device
- **`ztos_aci_set_volume(device_id, volume)`** - Adjust ACI device volume
- **`ztos_aci_list_user_contacts()`** - List user contacts on ACI devices [TODO]

#### Browser Interaction

- **`browser_interactions(task)`** - Perform browser automation and interaction tasks via MCP browser agent

#### Tool Safety Features

- **Timeout Protection**: Commands have built-in 30-second timeouts
- **Error Handling**: Comprehensive error messages for debugging
- **Encoding Support**: UTF-8 support for international characters
- **Permission Respect**: All operations respect system file permissions

### MCP Usage Examples

#### Through D-Bus Service (Recommended)

```python
from pydbus import SessionBus

bus = SessionBus()
service = bus.get("com.rigel.RigelService")

# System information and time
response = service.QueryWithTools("What time is it and what system am I running on?")

# File operations
response = service.QueryWithTools("Read the README.md file and give me a brief summary")

# Directory exploration with visual indicators
response = service.QueryWithTools("List all files in the current directory and show me their types")

# System commands with timeout protection
response = service.QueryWithTools("Check disk usage with 'df -h' and show system uptime")

# Combined operations
response = service.QueryWithTools(
    "Get the current time, list Python files in the current directory, and check who I am"
)

# File creation and management
response = service.QueryWithTools("Create a test file called 'hello.txt' with 'Hello World' content")

# Advanced system analysis
response = service.QueryWithTools(
    "Show me system information, current directory contents, and check if Python is installed"
)
```

#### Direct Python Usage

```python
from core.rigel import RigelOllama

# Initialize RIGEL with MCP support
rigel = RigelOllama(model_name="llama3.2")

# Define messages that require tool usage
messages = [
    ("system", "You are RIGEL with access to system tools. Use them when appropriate."),
    ("human", "What time is it and what files are in the current directory?"),
]

# Use inference_with_tools method (if available)
response = rigel.inference(messages=messages)
print(response.content)
```

### MCP Setup Instructions

When you first run RIGEL without MCP server configuration, you'll see this message:

```
Open server.py and add your custom mcp servers here before initializing
There is a basic mcp server built in inside core/mcp/rigel_tools_server.py
You can start it by typing
python core/mcp/rigel_tools_server.py
```

To set up MCP functionality:

1. **For basic functionality**: Start the built-in MCP server in a separate terminal:

   ```bash
   python core/mcp/rigel_tools_server.py
   ```

2. **For advanced functionality**: Edit `server.py` to configure multiple MCP servers:

   - Uncomment the `default_mcp = MultiServerMCPClient(...)` section
   - Modify server configurations to match your setup
   - Add additional MCP servers as needed

3. **Restart RIGEL** to load the new MCP configuration

#### MCP Security Notes

- All file operations respect system permissions
- Commands are executed in a controlled environment
- Sensitive operations require explicit user intent
- Error handling prevents system damage

## D-Bus Server

RIGEL's D-Bus server provides a powerful system-wide interface for AI assistance, complete with advanced tool capabilities and memory management.

### D-Bus Interface Details

- **Service Name**: `com.rigel.RigelService`
- **Interface**: `com.rigel.RigelService`
- **Object Path**: `/com/rigel/RigelService`

### Available D-Bus Endpoints

#### Core Inference Endpoints

- **`Query(query: str) -> str`**

  - **Description**: Performs basic inference with the configured backend
  - **Parameters**: `query` - The user's message/question
  - **Returns**: AI response as string
  - **Use Case**: Simple AI interactions without memory or tools
  - **Example**:
    ```python
    response = service.Query("What is artificial intelligence?")
    ```

- **`QueryWithMemory(query: str, thread_id: str) -> str`**

  - **Description**: Performs inference with persistent conversation memory
  - **Parameters**:
    - `query` - The user's message/question
    - `thread_id` - Unique identifier for conversation thread
  - **Returns**: AI response as string with full context awareness
  - **Use Case**: Multi-turn conversations with context retention
  - **Example**:
    ```python
    response = service.QueryWithMemory("My name is Alice and I'm a developer", "user123")
    follow_up = service.QueryWithMemory("What do you know about me?", "user123")
    ```

- **`QueryThink(query: str) -> str`**

  - **Description**: Performs advanced thinking/reasoning operations
  - **Parameters**: `query` - The problem or scenario requiring deep thought
  - **Returns**: AI reasoning response with detailed analysis
  - **Use Case**: Complex problem solving, analysis, and decision making
  - **Example**:
    ```python
    response = service.QueryThink("I need to choose between two job offers. Help me think through this decision.")
    ```

- **`QueryWithTools(query: str) -> str`**
  - **Description**: Performs inference with full MCP (Model Context Protocol) tools support
  - **Parameters**: `query` - The user's message/question that may require system operations
  - **Returns**: AI response with tool execution results integrated
  - **Use Case**: System administration, file management, real-time information
  - **Available Tools**:
    - `current_time()` - Get current date and time
    - `run_system_command(command)` - Execute shell commands
    - `read_file(path)` - Read file contents
    - `write_file(path, content)` - Write content to files
    - `list_directory(path)` - List directory contents
    - `get_system_info()` - Get comprehensive system information
  - **Example**:
    ```python
    response = service.QueryWithTools("What time is it?")
    response = service.QueryWithTools("List files in the current directory and read the README")
    response = service.QueryWithTools("Check system load and create a status report")
    ```

### Running the D-Bus Server

#### Using the Main Launcher (Recommended)

```bash
python main.py
```

Select option 1 for D-Bus server. The launcher will check dependencies and provide helpful setup instructions if needed.

#### Direct Launch

```bash
python dbus_server.py
```

The server will prompt you to choose between:

1. **Groq** (Cloud-based, high performance)
2. **Ollama** (Local, privacy-focused)

### D-Bus Client Examples

#### Basic Client Setup

```python
from pydbus import SessionBus

bus = SessionBus()
service = bus.get("com.rigel.RigelService")
```

#### Advanced Usage Patterns

```python
# Multi-modal conversation with memory
thread_id = "project_discussion"
service.QueryWithMemory("I'm working on a Python web scraping project", thread_id)
service.QueryWithMemory("What libraries should I use?", thread_id)
service.QueryWithMemory("Show me the project structure", thread_id)

# System administration with tools
service.QueryWithTools("Check system health: CPU, memory, disk usage")
service.QueryWithTools("List all Python projects in my home directory")
service.QueryWithTools("Create a backup script for my important files")

# Complex reasoning
service.QueryThink("Analyze the pros and cons of microservices vs monolithic architecture")
```

## Web Server

RIGEL's web server provides a modern REST API interface with automatic OpenAPI documentation, making it easy to integrate RIGEL into web applications, mobile apps, and other HTTP-based systems.

### Web API Endpoints

The web server provides the same functionality as the D-Bus server through HTTP endpoints:

| Endpoint                       | Method | Description                                 | Request Body                                 |
| ------------------------------ | ------ | ------------------------------------------- | -------------------------------------------- |
| `/`                            | GET    | Service information and available endpoints | None                                         |
| `/query`                       | POST   | Basic inference                             | `{"query": "string", "system_prompt": "string?"}` |
| `/query-with-memory`           | POST   | Inference with conversation memory using vector retrieval | `{"query": "string", "id": "string"}` |
| `/query-think`                 | POST   | Advanced thinking capabilities              | `{"query": "string", "system_prompt": "string?"}` |
| `/query-with-tools`            | POST   | Inference with MCP tools support            | `{"query": "string", "system_prompt": "string?"}` |
| `/rigel-natural-language`      | POST   | Memory-first natural language tool routing  | `{"query": "string", "id": "string"}` |
| `/analyze-image`               | POST   | Vision-based image analysis                 | `{"image_path": "string", "prompt": "string"}` |
| `/synthesize-text`             | POST   | Convert text to speech                      | `{"text": "string", "mode": "chunk/linear", "voice": "knight?"}` |
| `/list-voices`                 | GET    | List available voice models                 | None                                         |
| `/set-voice`                   | POST   | Switch active voice model                   | `{"voice": "hal"}`                           |
| `/clone-voice`                 | POST   | Start voice cloning from MP3 file           | `{"mp3_path": "string", "voice_name": "string", "language": "string?"}` |
| `/recognize-audio`             | POST   | Transcribe audio file to text               | Multipart form with `audio_file` and `model` |
| `/live-voice-recognition`     | WebSocket | Live voice recognition audio stream         | Binary audio frames + JSON control messages   |
| `/license-info`                | GET    | License and copyright information           | None                                         |
| `/admin/switch-inference-engine` | POST | Switch between GROQ and OLLAMA backends     | `{"engine": "groq" or "ollama"}`             |
| `/admin/current-inference-engine` | GET | Get current inference engine                | None                                         |

> Note: `/query-with-memory` uses a vector retriever to recall relevant session history and summarize it into the conversation context.

### Running the Web Server

#### Using Docker Compose (Recommended)

```bash
SERVER_TYPE=web docker compose up
```

This is the recommended way to start the web API, as it bundles RIGEL with its runtime environment and dependency configuration.

#### Direct Launch

```bash
python web_server.py
```

The server will start on `http://localhost:8000` with the following URLs available:

- **Main API**: http://localhost:8000
- **Interactive Documentation**: http://localhost:8000/docs
- **OpenAPI Schema**: http://localhost:8000/openapi.json

## Docker Deployment

RIGEL can be easily deployed using Docker, providing a consistent environment across different systems without worrying about dependencies.

This is the recommended deployment method for most users.

### Using Docker Compose

The project includes a `docker-compose.yml` file that allows you to start either the web server or D-Bus server with minimal setup.

```bash
# Start with default GROQ backend and D-Bus server
docker-compose up

# Start with OLLAMA backend and web server
INFERENCE_ENGINE=ollama docker-compose up

# Start with custom environment variables
INFERENCE_ENGINE=groq GROQ_API_KEY=your_key_here docker-compose up

# Start with D-Bus server instead of web server
SERVER_TYPE=dbus docker-compose up

# Start both Web + D-Bus servers together
SERVER_TYPE=hybrid docker-compose up
```

> Note: With `INFERENCE_ENGINE=ollama`, the container prefers a system Ollama if available. Mount your host binary (e.g. `/usr/bin/ollama:/usr/bin/ollama:ro`) or set `OLLAMA_HOST` to a reachable host (e.g. `http://host.docker.internal:11434`). The container starts a local `ollama serve` only when targeting a local endpoint and the binary is present.

### Docker Features

- **Ollama Integration**: When `INFERENCE_ENGINE=ollama` is set, the container uses a host/system Ollama if provided (via mounted binary or `OLLAMA_HOST`). It only starts a local `ollama serve` when pointing to a local endpoint and the binary exists in the container.
- **Persistent Models**: Ollama models are stored in a Docker volume to persist between container restarts
- **GPU Support**: Includes NVIDIA GPU support for accelerated inference
- **Server Type Selection**: Choose web server, D-Bus server, or hybrid mode (both) using the `SERVER_TYPE` environment variable
- **Port Mapping**: 
  - Port 8000: RIGEL Web API
  - Port 11434: Ollama API (when using Ollama backend)

### Starting the D-Bus Server with Docker

To run the D-Bus server in Docker, which allows for system-level integration:

```bash
# Start with D-Bus server and GROQ backend
SERVER_TYPE=dbus docker-compose up

# Start with D-Bus server and OLLAMA backend
SERVER_TYPE=dbus INFERENCE_ENGINE=ollama docker-compose up
```

When running the D-Bus server in Docker, you'll need to ensure proper D-Bus connectivity between the container and the host system. This may require additional configuration depending on your system setup.

### Starting the Web Server with Docker

The D-Bus server is the default mode when using Docker Compose:

```bash
# Start with D-Bus server and GROQ backend (default)
docker-compose up

# Start with web server and OLLAMA backend
INFERENCE_ENGINE=ollama docker-compose up

# With custom API key
GROQ_API_KEY=your_key_here docker-compose up
```

Once started, the web server will be accessible at http://localhost:8000 with documentation at http://localhost:8000/docs.

### Web API Usage Examples

#### Using curl

```bash
# Service information
curl http://localhost:8000/

# Basic query with default system prompt
curl -X POST "http://localhost:8000/query" \
     -H "Content-Type: application/json" \
     -H "X-API-Key": api_key \
     -d '{"query": "Hello RIGEL! Tell me about artificial intelligence."}'

# Basic query with custom system prompt
curl -X POST "http://localhost:8000/query" \
     -H "Content-Type: application/json" \
     -H "X-API-Key": api_key \
     -d '{"query": "Hello RIGEL! Tell me about artificial intelligence.", "system_prompt": "You are a helpful tech assistant that specializes in AI technologies."}'

# Query with memory and default system prompt
curl -X POST "http://localhost:8000/query-with-memory" \
     -H "Content-Type: application/json" \
     -H "X-API-Key": api_key \
     -d '{"query": "My name is Alice and I am a software developer", "id": "user123"}'

# Query with memory - continue conversation
# Note: `/query-with-memory` uses vector session retrieval for relevant past context.
curl -X POST "http://localhost:8000/query-with-memory" \
     -H "Content-Type: application/json" \
     -d '{"query": "What do you know about me?", "id": "user123"}'

# Advanced thinking
curl -X POST "http://localhost:8000/query-think" \
     -H "Content-Type: application/json" \
     -d '{"query": "I need to choose between two job offers. One pays more but has worse work-life balance. Help me think through this decision."}'

# Query with tools
curl -X POST "http://localhost:8000/query-with-tools" \
     -H "Content-Type: application/json" \
     -d '{"query": "What time is it? Also, list the files in the current directory and summarize any README files you find."}'

# Natural language tool routing
curl -X POST "http://localhost:8000/rigel-natural-language" \
     -H "Content-Type: application/json" \
     -d '{"query": "Check the system status and summarize what services are running.", "id": "session-123"}'

# Image analysis
curl -X POST "http://localhost:8000/analyze-image" \
     -H "Content-Type: application/json" \
     -d '{"image_path": "/tmp/screenshot.png", "prompt": "Describe the main objects and any visible text in this image."}'

# Text synthesis (with optional voice selection)
curl -X POST "http://localhost:8000/synthesize-text" \
     -H "Content-Type: application/json" \
     -d '{"text": "Hello, this is RIGEL speaking! I am now available via web API.", "mode": "chunk", "voice": "knight"}'

# List available voices
curl -X GET "http://localhost:8000/list-voices"

# Set active voice
curl -X POST "http://localhost:8000/set-voice" \
     -H "Content-Type: application/json" \
     -d '{"voice": "hal"}'

# Clone a voice from an MP3 sample
curl -X POST "http://localhost:8000/clone-voice" \
     -H "Content-Type: application/json" \
     -d '{"mp3_path": "/path/to/voice_sample.mp3", "voice_name": "myvoice", "language": "English (U.S.)"}'

# Audio recognition
curl -X POST "http://localhost:8000/recognize-audio" \
     -F "audio_file=@path/to/audio.wav" \
     -F "model=tiny"

# License information
curl http://localhost:8000/license-info
```

#### Using Python requests

```python
import requests
import json

# Base URL and API key
base_url = "http://localhost:8000"
api_key = "rigel_your_api_key_here"
headers = {
    "Content-Type": "application/json",
    "X-API-Key": api_key
}

# Basic query with default system prompt
response = requests.post(
    f"{base_url}/query",
    headers=headers,
    json={"query": "What is machine learning?"}
)
print(response.json())

# Basic query with custom system prompt
response = requests.post(
    f"{base_url}/query",
    headers=headers,
    json={
        "query": "What is machine learning?",
        "system_prompt": "You are an AI expert specializing in explaining complex concepts to beginners."
    }
)
print(response.json())

# Query with memory
response = requests.post(
    f"{base_url}/query-with-memory",
    headers=headers,
    json={
        "query": "Remember that I am working on a Python project",
        "id": "session_001"
    }
)
print(response.json())

# Follow up with memory
response = requests.post(
    f"{base_url}/query-with-memory",
    headers=headers,
    json={
        "query": "What programming language am I using?",
        "id": "session_001"
    }
)
print(response.json())

# Query with tools
response = requests.post(
    f"{base_url}/query-with-tools",
    headers=headers,
    json={"query": "Check system information and current time"}
)
print(response.json())

# List available voices
response = requests.get(
    f"{base_url}/list-voices",
    headers=headers,
)
print(response.json())

# Set active voice
response = requests.post(
    f"{base_url}/set-voice",
    headers=headers,
    json={"voice": "hal"}
)
print(response.json())

# Text synthesis (with optional voice override)
response = requests.post(
    f"{base_url}/synthesize-text",
    headers=headers,
    json={
        "text": "This is a test of the voice synthesis system",
        "mode": "chunk",
        "voice": "knight"
    }
)
print(response.json())

# Clone a voice from an MP3 sample
response = requests.post(
    f"{base_url}/clone-voice",
    headers=headers,
    json={
        "mp3_path": "/path/to/voice_sample.mp3",
        "voice_name": "myvoice",
        "language": "English (U.S.)"
    }
)
print(response.json())

# Audio recognition
with open("audio.wav", "rb") as audio_file:
    response = requests.post(
        f"{base_url}/recognize-audio",
        headers={"X-API-Key": api_key},  # Note: no Content-Type for multipart
        files={"audio_file": audio_file},
        data={"model": "tiny"}
    )
print(response.json())
```

#### Using JavaScript/Node.js

```javascript
const axios = require("axios");

const baseURL = "http://localhost:8000";
const apiKey = "rigel_your_api_key_here";

// Configure default headers
const apiClient = axios.create({
  baseURL,
  headers: {
    "Content-Type": "application/json",
    "X-API-Key": apiKey,
  },
});

// Basic query
async function basicQuery() {
  try {
    const response = await apiClient.post("/query", {
      query: "Explain quantum computing in simple terms",
    });
    console.log(response.data);
  } catch (error) {
    console.error("Error:", error.response?.data || error.message);
  }
}

// Query with memory
async function queryWithMemory() {
  try {
    // Start conversation
    let response = await apiClient.post("/query-with-memory", {
      query: "I'm learning web development with React",
      id: "webdev_session",
    });
    console.log("First response:", response.data);

    // Continue conversation
    response = await apiClient.post("/query-with-memory", {
      query: "What should I learn next?",
      id: "webdev_session",
    });
    console.log("Follow-up response:", response.data);
  } catch (error) {
    console.error("Error:", error.response?.data || error.message);
  }
}

// Query with tools
async function queryWithTools() {
  try {
    const response = await apiClient.post("/query-with-tools", {
      query: "What's the current time and what files are in this directory?",
    });
    console.log(response.data);
  } catch (error) {
    console.error("Error:", error.response?.data || error.message);
  }
}

// Handle rate limiting
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 429) {
      console.log("Rate limit hit, retrying in 60 seconds...");
      // Implement retry logic here
    }
    return Promise.reject(error);
  }
);

// Run examples
basicQuery();
queryWithMemory();
queryWithTools();
```

The web server provides the same powerful AI capabilities as the D-Bus interface but with the flexibility and accessibility of HTTP/REST APIs, making it perfect for web applications, mobile apps, and cross-platform integrations.

## System Prompts

RIGEL allows you to customize the system prompt for all inference endpoints. You can provide a custom system prompt that defines the assistant's personality, capabilities, or domain expertise.

### Default System Prompt

If no custom system prompt is provided, RIGEL will use a default system prompt that configures the assistant as an academic helper for NSBM Green University.

### Custom System Prompts

All inference endpoints (`/query`, `/query-with-memory`, `/query-think`, and `/query-with-tools`) accept an optional `system_prompt` parameter that allows you to override the default system prompt.

#### Examples

**Using curl:**

```bash
# Query with custom system prompt
curl -X POST "http://localhost:8000/query" \
     -H "Content-Type: application/json" \
     -H "X-API-Key": your_api_key \
     -d '{"query": "Tell me about climate change", "system_prompt": "You are a climate scientist who explains environmental issues in simple terms."}'

# Query with memory and custom system prompt
curl -X POST "http://localhost:8000/query-with-memory" \
     -H "Content-Type: application/json" \
     -H "X-API-Key": your_api_key \
     -d '{"query": "Tell me about rising sea levels", "id": "climate_discussion", "system_prompt": "You are a climate scientist who explains environmental issues in simple terms."}'
```

**Using Python:**

```python
import requests

# Configure API client
base_url = "http://localhost:8000"
headers = {
    "Content-Type": "application/json",
    "X-API-Key": "your_api_key_here"
}

# Define a custom system prompt
medical_prompt = """
You are a helpful medical assistant providing general health information.
Always clarify that you're not a doctor and your advice is not a substitute for professional medical care.
Focus on evidence-based information and avoid prescribing treatments.
"""

# Query with custom system prompt
response = requests.post(
    f"{base_url}/query",
    headers=headers,
    json={
        "query": "What are symptoms of dehydration?",
        "system_prompt": medical_prompt
    }
)
print(response.json())
```

### System Prompt Best Practices

1. **Be specific**: Clearly define the role, personality, and constraints of the assistant
2. **Include guidance**: Add instructions on how to format responses or what topics to focus on
3. **Set boundaries**: Define what the assistant should or should not do
4. **Keep it concise**: While detailed instructions help, overly long system prompts may reduce effectiveness
5. **Test iteratively**: Try different system prompts to find what works best for your use case

## Environment Variables

- `GROQ_API_KEY`: Required for Groq backend usage
- `INFERENCE_ENGINE`: Set to "groq" or "ollama" to specify the default inference engine
- `RIGEL_ADMIN_KEY`: Admin key for accessing administrative endpoints
- `RIGEL_SYSTEM_PROMPT`: Override the default assistant system prompt from `.env` or the environment. Use `\n` for line breaks when defining a multi-line prompt.
- `VOICE`: Default Piper TTS voice model name (default: `knight`). Available models are stored in `core/synthesis_assets/` as `.onnx` files.
- `VOICE_RECOGNITION_MODEL`: Whisper model for speech recognition (default: `tiny`). Options: `tiny`, `base`, `small`, `medium`, `large`.

## Logging

RIGEL includes comprehensive logging capabilities. Logs are written to:

- `core/rigel.log` - Main application logs
- `core/syslog.log` - System logs

Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL

## Testing

RIGEL includes a comprehensive test suite under the `tests/` directory. Tests are written with [pytest](https://docs.pytest.org/) and cover both unit and integration scenarios.

### Running Tests

```bash
# Run all tests
python -m pytest tests/ -v

# Run a specific test file
python -m pytest tests/test_rigel_core.py -v

# Run with coverage (requires pytest-cov)
pip install pytest-cov
python -m pytest tests/ -v --cov=. --cov-report=term-missing
```

### Test Structure

| File | Type | Description |
|------|------|-------------|
| `test_version.py` | Unit | Version format validation |
| `test_logger.py` | Unit | `ColoredFormatter` level colors, `SysLog` creation and logging methods |
| `test_os_tools.py` | Unit | `OSTools` command execution, temporary programs, system info, uptime formatting, cleanup |
| `test_synth_preprocess.py` | Unit | TTS `preprocess_for_synthesis` pipeline, `_split_text_into_chunks` sentence-aware chunking, `Recognizer._extract_confidence` |
| `test_rigel_core.py` | Unit | Core agent logic — see breakdown below |
| `test_web_server_db.py` | Integration | SQLite API key management, tenant CRUD, rate limiting, usage tracking |
| `test_user_tools.py` | Integration | User-defined tools CRUD, RAG data management, tenant isolation |

### Agent / Memory / Tools Coverage (`test_rigel_core.py`)

| Test Class | Tests | Covers |
|-----------|-------|--------|
| `TestContinuityBreakers` | 10 | All 10 continuity-breaker regex patterns (task done, impossible, stuck, etc.), case-insensitivity, false-positive prevention |
| `TestEscapeTemplateBraces` | 5 | `_escape_template_braces` — tuples, dicts, already-escaped, passthrough |
| `TestChunkToText` | 6 | `_chunk_to_text` — None, strings, content objects, list-of-strings, list-of-dicts |
| `TestToolsMemoryStore` | 7 | `_build_tools_memory_context` (populated / empty / max_turns), `clear_tools_memory`, turn accumulation and 20-turn trimming |
| `TestStreamFileManagement` | 2 | `_prepare_method_stream_file` path creation, write-and-readback |
| `TestSanitizeNaturalLanguageOutput` | 6 | Think-tag removal, `CALL_TOOL_AGENT` prefix stripping (all variants), whitespace collapse, markdown char removal |
| `TestNormalizeHomePaths` | 3 | `~` expansion, absolute path preservation, tilde-in-word no-op |
| `TestExtractToolAgentTask` | 5 | Extraction from `CALL_TOOL_AGENT: <task>`, path normalization, variant formats (`_TOOL_`, `-TOOL-`, ` TOOL `) |
| `TestResolveToolTask` | 2 | `_resolve_tool_task` extraction path + no-LLM fallback |
| `TestLooksLikeCapabilityRefusal` | 7 | All 5 refusal patterns (no-access, cannot-access, no-real-time-data, unable-to), normal passthrough |
| `TestCallToolAgentDetection` | 5 | D-Bus style bracketed `[CALL_TOOL_AGENT: ...]` detection, variants, bracket requirement |
| `TestRigelWorkflow` | 4 | `_setup_workflow` app/memory creation, `get_conversation_history` empty state, `clear_memory` / `clear_tools_memory` |

### Tests Don't Need Running Servers

Unit tests are self-contained — they don't require a running LLM, ChromaDB, D-Bus daemon, or API server. Integration tests use temporary SQLite databases and never touch real data. Heavy dependencies (LangChain, FastAPI, Whisper, etc.) are mocked out with `unittest.mock`.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0).

This means you can:

- Use the software for any purpose
- Study and modify the source code
- Share copies of the software
- Share modified versions

However, if you run a modified version on a server and provide network services, you must also provide the source code of your modifications to users of that service.

See the [LICENSE](LICENSE) file for the full license text.

## Support

For support, please open an issue in the GitHub repository or contact Zerone Laboratories.

### Additional Documentation

- **[Voice Setup Guide](VOICE_SETUP.md)** - Complete guide for setting up voice features
- **[Changelog](CHANGELOG.md)** - Version history and new features
- **[License](LICENSE)** - Full AGPL-3.0 license text

## Keywords & Topics

**AI Assistant** • **Virtual Assistant** • **Multi-LLM** • **Agentic AI** • **Ollama** • **Groq** • **Python AI Framework** • **Open Source AI** • **Local AI** • **Cloud AI** • **D-Bus** • **MCP Tools** • **AI Inference Engine** • **Chatbot Framework** • **LLM Backend** • **AI Memory** • **RAG** • **LLAMA** • **Transformers** • **Voice Recognition** • **Speech Synthesis** • **Voice Cloning** • **TTS** • **STT** • **Whisper** • **Piper** • **AI Development** • **Machine Learning** • **Natural Language Processing** • **Conversational AI** • **AI Tools** • **System Integration**

---

An effort to make it easier for the opensource community to build your own Virtual Assistant.

**Zerone Laboratories Systems - RIGEL Engine v5.0.0[Dev]**

## Monetization & API Keys

RIGEL Web Service includes built-in API key authentication and usage tracking for commercial deployment.

### Authentication

All API endpoints (except root `/` and `/license-info`) require authentication via API key:

```bash
# Include API key in requests
curl -X POST "http://localhost:8000/query" \
     -H "Content-Type: application/json" \
     -H "X-API-Key: rigel_your_api_key_here" \
     -d '{"query": "Hello RIGEL!"}'
```

### API Key Management

#### Using the Management Script

```bash
# Create new API key
python manage_keys.py create "Customer Name" pro

# List all tenants
python manage_keys.py list

# Get usage statistics
python manage_keys.py usage 1

# Deactivate/activate tenant
python manage_keys.py deactivate 1
python manage_keys.py activate 1
```

#### Using Admin API

Set admin key via environment variable:

```bash
export RIGEL_ADMIN_KEY="your_secure_admin_key"
```

If `RIGEL_ADMIN_KEY` is not set, the web server auto-generates an admin key and persists it to `.xadminkey` in the project directory (so it stays stable across restarts).

For a simple manual testing UI, open:

- `http://localhost:8000/ui/`

Admin endpoints:

```bash
# Create new API key
curl -X POST "http://localhost:8000/admin/create-key" \
     -H "Content-Type: application/json" \
     -H "X-Admin-Key: your_secure_admin_key" \
     -d '{"name": "Customer Name", "plan": "pro"}'

# Get usage stats
curl -H "X-Admin-Key: your_secure_admin_key" \
     "http://localhost:8000/admin/usage/1"

# List all tenants
curl -H "X-Admin-Key: your_secure_admin_key" \
     "http://localhost:8000/admin/list-tenants"
```

### Subscription Plans

| Plan       | Monthly Quota    | Daily Quota    | Rate Limit (req/min) | Features                |
| ---------- | ---------------- | -------------- | -------------------- | ----------------------- |
| Free       | 1,000 requests   | 100 requests   | 10                   | Basic inference only    |
| Pro        | 20,000 requests  | 1,000 requests | 60                   | All features            |
| Enterprise | 100,000 requests | 5,000 requests | 300                  | All features + priority |

### Usage Tracking

The system tracks:

- **Request count** per tenant per endpoint
- **Token estimation** for billing purposes
- **Response time** for performance monitoring
- **Rate limiting** to prevent abuse

Token multipliers by endpoint:

- `/query`, `/query-with-memory`: 1x
- `/query-think`: 2x (advanced reasoning)
- `/query-with-tools`: 3x (system operations)
- Voice endpoints: 1x

### Production Deployment

For production deployment with monetization:

1. **Set secure admin key**:

   ```bash
   export RIGEL_ADMIN_KEY="$(openssl rand -base64 32)"
   ```

2. **Configure database backups**:

   ```bash
   # Backup usage database
   cp rigel_usage.db rigel_usage_backup_$(date +%Y%m%d).db
   ```

3. **Set up SSL/TLS** with reverse proxy (Nginx/Caddy)

4. **Monitor usage** and set up billing integration:

   ```python
   # Example: Export usage data for billing
   import sqlite3

   conn = sqlite3.connect("rigel_usage.db")
   cursor = conn.cursor()

   # Get monthly usage for billing
   cursor.execute("""
       SELECT t.name, t.plan, COUNT(u.id) as requests,
              SUM(u.tokens_estimated) as tokens
       FROM tenants t
       LEFT JOIN usage u ON t.id = u.tenant_id
       WHERE u.timestamp >= date('now', '-30 days')
       GROUP BY t.id
   """)
   ```

### Rate Limiting

Built-in rate limiting per plan:

- **Free**: 10 requests/minute
- **Pro**: 60 requests/minute
- **Enterprise**: 300 requests/minute

Quota enforcement:

- **Daily limits** reset at midnight UTC
- **Monthly limits** reset on the same day each month
- **429 Too Many Requests** returned when limits exceeded
