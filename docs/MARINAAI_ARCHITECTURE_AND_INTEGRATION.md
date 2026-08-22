# MarinaAI Architecture & High-Performance Intelligence Integration

> **Document Version**: v1.0-Integration  
> **Authors**: Antigravity AI & Core Infrastructure Team  
> **Status**: Approved Architecture Blueprint & Implementation Specification

---

## 1. System Overview & Core Philosophy

**MarinaAI** is a zero-UI, voice-driven, hotkey-activated ambient personal AI assistant designed for seamless multitasking. It enables users to dictate queries, ingest clipboard context, and receive low-latency synthesized voice responses (TTS) or clipboard-injected content without leaving their active window.

```
                          ┌───────────────────────────┐
                          │   User Hotkey / Trigger   │
                          │   (Global Keyboard Hook)  │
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
                          [STT Transcription Engine]
              (Faster-Whisper [Local Default] / Optional Groq / OpenAI)
                                        │
                                        ▼
                  =============================================
                  🔥 UPGRADED: Unified Intelligence Router
                  =============================================
                     ┌──────────────────┼──────────────────┐
                     ▼                  ▼                  ▼
              [Groq Cloud LPU]    [OpenRouter API]   [Browser ChatGPT]
              (Sub-200ms TTFT)    (400+ Free/Frontier) (Headless Web UI)
                     └──────────────────┬──────────────────┘
                                        │ (Real-time SSE Sentence Stream)
                                        ▼
                         [Sentence-Chunking Pipeline]
                         (Regex / Punctuation Buffer)
                                        │
             ┌──────────────────────────┴──────────────────────────┐
             ▼                                                     ▼
   [TTS Synthesis & Playback]                            [Clipboard Injection]
   (Piper Local / OpenAI TTS)                            (-CLIPSTART- / -CLIPEND-)
```

---

## 2. In-Depth Component Analysis & Gaps Identified

### 2.1 Audio Ingestion & Hotkey Hooks (`audio_recorder.py`, `keyboard_handler.py`)
- **Strengths**: Lightweight `sounddevice` recording and background timeout watchdog.
- **Architectural Gaps**:
  - Global hotkeys on Linux using `pynput` only detect keypresses when the terminal window is focused.
  - Recording pipeline writes uncompressed `.wav` files to disk on every interaction without automatic garbage collection.

### 2.2 Transcription Subsystem (`transcriber.py`, `transcription_apis/`)
- **Core Design Invariant: 100% Local STT by Default**:
  - **Default Engine (`FasterWhisper`)**: Runs entirely on the user's local CPU / CUDA GPU using quantized local models (`tiny.en`, `base.en`). **Zero audio data or voice waveforms ever leave the user's machine.**
- **Optional Hosted STT (Opt-in Escape Hatch)**:
  - Users can optionally configure **Groq Cloud Whisper LPU (`whisper-large-v3-turbo`)** or **OpenAI Whisper** if they explicitly choose cloud-accelerated transcription.

### 2.3 LLM & Completion Subsystem (`chat_completions.py`, `llm_apis/`)
- **Current State**:
  - `llm_apis/groq_api.py` contains a critical bug: copy-pasted `OpenRouterClient` code pointing to `openrouter.ai`.
  - Groq is omitted from `CompletionManager.setup_client()`.
  - `openrouter_api.py` sets `stream=False`, forcing the entire paragraph to generate before sending to TTS.
- **Integration Target**:
  - Replace fragile ad-hoc API clients with our battle-tested, high-performance `chatgpt_cli.providers` engine (`GroqProvider`, `OpenRouterProvider`, `BrowserProvider`, `ProviderRouter`).
  - Enable true **Server-Sent Events (SSE) streaming token accumulation** with live sentence buffer parsing.

---

## 3. Unified Intelligence Integration Architecture

### 3.1 Provider Matrix & Capabilities in MarinaAI

| Provider Subsystem | Target Model | Key Strengths | MarinaAI Application |
| :--- | :--- | :--- | :--- |
| **Groq Cloud LPU** | `groq/compound-mini`<br>`whisper-large-v3-turbo` | Sub-200ms latency, 450 T/s throughput, streaming tool use. | **Default Voice Engine**: Starts voice synthesis in <300ms. |
| **OpenRouter API** | `meta-llama/llama-3.3-70b-instruct`<br>`nvidia/nemotron-3.5-lightning:free`<br>`deepseek/deepseek-r1` | 400+ models, 1M context free tier, deep reasoning. | **Deep Reasoning & Code Audits**: Complex clipboard code analysis. |
| **Browser Automation** | `chatgpt-4o`<br>`chatgpt-o1` | Zero-API-key fallback, web research, vision analysis. | **Offline / Web Fallback**: Seamless headless browser query. |

---

### 3.2 Real-Time Sentence Chunking & Audio Streaming Pipeline

To eliminate user-perceived voice latency, the completion stream emits sentence boundaries (`.`, `!`, `?`, `\n`) directly to the TTS worker pool:

```python
def stream_sentences_from_tokens(token_generator, start_marker="-CLIPSTART-", end_marker="-CLIPEND-"):
    """
    Consumes raw SSE token deltas and yields ready sentences for TTS
    while routing clipboard blocks directly to the OS clipboard.
    """
    buffer = []
    in_clipboard_block = False
    clip_buffer = []

    for update_type, chunk in token_generator:
        if update_type != "token":
            continue
        
        buffer.append(chunk)
        current_text = "".join(buffer)

        # Check for clipboard tags
        if start_marker in current_text and not in_clipboard_block:
            in_clipboard_block = True
            pre_text, _, post_text = current_text.partition(start_marker)
            if pre_text.strip():
                yield ("sentence", pre_text.strip())
            buffer = [post_text]
            continue

        if end_marker in current_text and in_clipboard_block:
            in_clipboard_block = False
            clip_text, _, post_text = current_text.partition(end_marker)
            yield ("clipboard_text", clip_text.strip())
            buffer = [post_text]
            continue

        if not in_clipboard_block:
            # Match sentence terminators followed by whitespace or EOF
            sentences = re.split(r'(?<=[.!?\n])\s+', current_text)
            if len(sentences) > 1:
                for s in sentences[:-1]:
                    if s.strip():
                        yield ("sentence", s.strip())
                buffer = [sentences[-1]]

    # Flush remaining text
    remaining = "".join(buffer).strip()
    if remaining:
        if in_clipboard_block:
            yield ("clipboard_text", remaining)
        else:
            yield ("sentence", remaining)
```

---

### 3.3 Multi-Agent Voice Review Commands

MarinaAI can now execute autonomous multi-agent reviews via voice:
- **Voice Trigger**: *"Marina, analyze this clipboard snippet for security and performance."*
- **Action**: Dispatches `AgentOrchestrator` across Groq and OpenRouter in parallel, generating an `EvidenceGraph` action plan and reading the executive summary aloud while copying the full report to the clipboard.

---

## 4. Implementation Roadmap & Milestones

1. **Milestone 1: Core LLM & Transcription Modernization**
   - Wire `chatgpt_cli.providers` (`GroqProvider`, `OpenRouterProvider`, `BrowserProvider`) into `CompletionManager`.
   - Add Groq `whisper-large-v3-turbo` transcription engine to `transcriber.py`.
2. **Milestone 2: Low-Latency SSE Streaming Buffer**
   - Implement streaming sentence parsing directly into `TTS.py`.
3. **Milestone 3: Voice-Triggered Multi-Agent & RLM Capabilities**
   - Connect `AgentOrchestrator` and `RLMEngine` to clipboard voice workflows.
4. **Milestone 4: Cross-Platform Background Daemon & Hotkey Fix**
   - Implement Linux rootless evdev / uinput global keyboard hook for reliable background hotkeys.
