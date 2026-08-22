# 🔊 MarinaAI

> **Zero-UI Ambient Desktop AI Assistant with 100% Local-First Speech-to-Text, Sub-200ms Voice Streaming, and Native Linux GNOME Integration.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![STT: 100% Local](https://img.shields.io/badge/STT-100%25%20Local%20Whisper-brightgreen.svg)](#-local-first-speech-to-text)
[![Latency: Sub-200ms](https://img.shields.io/badge/Voice%20TTFA-Sub--200ms-blue.svg)](#-sub-200ms-voice-streaming-architecture)
[![Desktop: GNOME & Wayland](https://img.shields.io/badge/Linux-GNOME%20%7C%20Wayland%20%7C%20D--Bus-orange.svg)](#-linux-gnome-desktop-integration)

---

## 🌟 What is MarinaAI?

**MarinaAI** is a high-performance, zero-UI ambient voice assistant designed for seamless desktop multitasking. It lives invisibly in your desktop environment, listening when triggered, reading your clipboard on demand, and streaming synthesized speech or structured content directly back to your workflow—without you ever leaving your active window.

```
                          ┌───────────────────────────┐
                          │   Global Hotkey Trigger   │
                          │   (Wayland / XDG Portal)  │
                          └─────────────┬─────────────┘
                                        │
             ┌──────────────────────────┴──────────────────────────┐
             ▼                                                     ▼
   [Single Tap: Voice Query]                            [Double Tap: Voice + Clipboard]
             │                                                     │
             └──────────────────────────┬──────────────────────────┘
                                        │
                                        ▼
                          [Audio Recording Subsystem]
                         (sounddevice / numpy / WAV)
                                        │
                                        ▼
                         [Local-First STT Transcription]
                   (100% Local Faster-Whisper / whisper.cpp)
                                        │
                                        ▼
                  =============================================
                  ⚡ Unified Multi-Provider Intelligence Core
                  =============================================
                     ┌──────────────────┼──────────────────┐
                     ▼                  ▼                  ▼
              [Groq Cloud LPU]    [OpenRouter API]   [Browser ChatGPT]
              (Sub-200ms TTFT)    (400+ Free/Frontier) (Headless Web UI)
                     └──────────────────┬──────────────────┘
                                        │ (Real-time SSE Sentence Stream)
                                        ▼
                         [Streaming Sentence Buffer]
                         (Micro-Tokenizer & Lookahead)
                                        │
             ┌──────────────────────────┴──────────────────────────┐
             ▼                                                     ▼
   [TTS Synthesis & Playback]                            [Clipboard Injection]
   (Piper Local / OpenAI TTS)                            (-CLIPSTART- / -CLIPEND-)
```

---

## ✨ Key Features

### 🔒 Local-First Speech-to-Text
* **100% Local Privacy**: Audio dictation is processed entirely on your local CPU / CUDA GPU using quantized Faster-Whisper (`tiny.en`, `base.en`). **Zero voice waveforms ever leave your computer.**
* **Optional Cloud Transcription**: Opt-in support for Groq Cloud Whisper (`whisper-large-v3-turbo`) or OpenAI Whisper for cloud acceleration.

### ⚡ Sub-200ms Voice Streaming Engine
* **Real-time Sentence Micro-Tokenizer**: Replaces naive regex splitting with a sliding-window boundary parser that tracks code blocks, abbreviations (`"Dr."`, `"e.g."`), and decimal numbers (`"3.14"`).
* **Streaming Audio Synthesis**: Emits complete sentences into Piper TTS on the fly, achieving ultra-low Time-To-First-Audio (TTFA) without waiting for the full LLM completion.

### 🖥️ Native Linux GNOME & Wayland Integration
* **GNOME Shell Top Bar Extension**: Status indicator in the GNOME panel with active listening visualizers, model selector dropdown, and quick settings toggle.
* **Session D-Bus Service (`org.marina.Assistant`)**: Clean IPC interface for external scripts, status events, and desktop widgets.
* **Wayland Global Shortcuts**: XDG Desktop Portal integration (`org.freedesktop.portal.GlobalShortcuts`) ensuring hotkeys work globally across all Linux windows.

### 🧠 Heterogeneous Multi-Provider Intelligence
* **Groq Cloud LPU**: Sub-200ms latency at 450 tokens/sec (`groq/compound-mini`).
* **OpenRouter API**: Access to 400+ frontier and 100% free models (`meta-llama/llama-3.3-70b-instruct`, `nvidia/nemotron-3.5-lightning:free` 1M context, `deepseek/deepseek-r1`).
* **Browser ChatGPT Automation**: Zero-API-key web automation fallback (`chatgpt-4o`, `chatgpt-o1`).
* **Autonomous Multi-Agent Voice Reviews**: Dictate *"Marina, analyze this clipboard snippet for security and performance"* to run concurrent specialist audits and receive an adjudicated executive action plan.

---

## ⌨️ Hotkey Controls

| Hotkey Trigger | Action | Behavior |
| :--- | :--- | :--- |
| **`Ctrl + Alt + R`** (Single Tap) | **Voice Dictation** | Press once to start speaking; press again to finish and receive voice answer. |
| **`Ctrl + Alt + R`** (Double Tap) | **Voice + Clipboard** | Rapidly press `R` twice to attach active system clipboard text to prompt. |
| **`Ctrl + Alt + E`** | **Instant Barge-In / Cancel** | Immediately stops recording, cancels LLM streaming, and purges TTS audio. |
| **`Ctrl + Alt + W`** | **Clear Context** | Wipes conversational memory to start a fresh thread. |

---

## 🚀 Quickstart Guide

### 1. Installation

```bash
# 1. Clone the repository
git clone git@github.com:Anmol-M-0/MarinaAI.git
cd MarinaAI

# 2. Create and activate Python virtual environment
python3 -m venv venv
source venv/bin/activate

# 3. Install core dependencies & local Whisper
pip install -r requirements.txt
pip install -r faster_whisper_requirements.txt
```

### 2. Configuration

Copy the example configuration to `config.py`:

```bash
cp EXAMPLE.config config.py
```

Set your desired backends in `config.py` and API keys in `.env`:

```ini
# .env (Optional - required only if using hosted APIs)
GROQ_API_KEY=gsk_...
OPENROUTER_API_KEY=sk-or-v1-...
OPENAI_API_KEY=sk-...
```

```python
# config.py
# 100% Local STT by default
TRANSCRIPTION_API = "FasterWhisper"
WHISPER_MODEL = "tiny.en"

# LLM Intelligence Engine
COMPLETIONS_API = "groq"          # Options: "groq", "openrouter", "openai", "ollama", "lm_studio"
COMPLETION_MODEL = "groq/compound-mini"

# TTS Engine
TTS_ENGINE = "piper"              # Options: "piper" (local/fast), "openai"
```

### 3. Running MarinaAI

```bash
python3 main.py
```

---

## 📁 Repository Structure

```
MarinaAI/
├── docs/
│   ├── MARINAAI_ARCHITECTURE_AND_INTEGRATION.md  # Comprehensive architecture & integration blueprint
│   ├── CHATGPT_OVERHAUL_BLUEPRINT.md             # Systems overhaul blueprint (Rust core, PipeWire, GNOME)
│   └── CHATGPT_MARINAAI_INTEGRATION_REVIEW.md    # Staff/Principal architecture review
├── llm_apis/                                     # LLM backend implementations
│   ├── groq_api.py                               # Groq LPU streaming client
│   ├── openrouter_api.py                         # OpenRouter API client
│   ├── openai_api.py                             # OpenAI API client
│   ├── anthropic_api.py                          # Anthropic Claude API client
│   ├── ollama_api.py                             # Local Ollama client
│   └── lm_studio.py                              # Local LM Studio client
├── transcription_apis/                           # STT transcription implementations
│   ├── faster_whisper_api.py                     # Local Faster-Whisper (Default)
│   └── openai_api.py                             # Hosted OpenAI Whisper API
├── TTS_apis/                                     # Text-To-Speech backends
│   ├── piper_api.py                              # Fast local Piper TTS
│   └── openai_api.py                             # Hosted OpenAI TTS
├── audio_recorder.py                             # Sounddevice audio capture
├── transcriber.py                                # STT Manager
├── chat_completions.py                           # LLM Streaming & Sentence Router
├── TTS.py                                        # Real-time TTS Manager
├── keyboard_handler.py                           # Global hotkey hook
├── main.py                                       # Main application lifecycle
└── EXAMPLE.config                                # Master configuration template
```

---

## 📜 License

Distributed under the **MIT License**. See [`LICENSE`](/LICENSE) for details.
