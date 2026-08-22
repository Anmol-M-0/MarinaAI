# MarinaAI Unified Master Architecture

A cohesive master blueprint synthesizing the **Core Systems/Audio/MCP Architecture** and the **GNOME Dual-Surface UI Architecture**.

The complete specification is available in [`MarinaAI/docs/UNIFIED_COHESIVE_MASTER_BLUEPRINT.md`](./UNIFIED_COHESIVE_MASTER_BLUEPRINT.md).

---

### 🌐 1. The 5-Plane Unified Architecture

ChatGPT organized the entire system into 5 distinct latency planes to ensure deterministic performance:

```
┌──────────────────┬─────────────────────────────────────────────────┬─────────────────┐
│ Plane            │ Responsibility                                  │ Latency Target  │
├──────────────────┼─────────────────────────────────────────────────┼─────────────────┤
│ 1. RT Media      │ PipeWire capture/playback, VAD, lock-free SPSC  │ < 10 ms         │
│ 2. Interaction   │ Whisper STT, Piper TTS, Dictation, Session FSM  │ 10 – 100 ms     │
│ 3. Intelligence  │ LLM Router (Groq/OpenRouter), Multi-Agent, MCP  │ 50 ms – seconds │
│ 4. Presentation  │ D-Bus, GNOME Ambient Island, Libadwaita Hub     │ 16 – 100 ms     │
│ 5. Persistence   │ SQLite preferences, Vector RAG, Session storage │ Asynchronous    │
└──────────────────┴─────────────────────────────────────────────────┴─────────────────┘
```

---

### 🏛️ 2. End-to-End System Topology

```
                                   USER
                                    │
                     ┌──────────────┴──────────────┐
                     │                             │
              Microphone                    Global Hotkeys
                     │                             │
                     ▼                             ▼
              ┌────────────┐              XDG Global Shortcuts
              │  PipeWire  │                       │
              └─────┬──────┘                       │
                    │ RT Audio Frames              │
                    ▼                              │
       ╔══════════════════════════════╗            │
       ║      RUST RT AUDIO PLANE     ║◄───────────┘
       ║                              ║
       ║ • PipeWire RT callback       ║
       ║ • Incremental VAD & RMS      ║
       ║ • Lock-free SPSC Ring Buffer ║
       ║ • Atomic generation_id purge ║
       ╚══════════════╤═══════════════╝
                      │
             Lock-Free Shared Queues (Zero Allocations)
                      │
                      ▼
              ┌─────────────────┐
              │    marinad      │ (systemd user service)
              │ State & Router  │
              └────────┬────────┘
                       │
           ┌───────────┼──────────────────────────┐
           │           │                          │
           ▼           ▼                          ▼
      ┌─────────┐ ┌──────────────┐        ┌──────────────┐
      │ STT     │ │ Orchestrator │        │ Dictation    │
      │ Worker  │ │              │        │ Subsystem    │
      │ whisper │ │ • Groq / OR  │        │ (uinput /    │
      └────┬────┘ │ • Multi-Agent│        │  wtype)      │
           │      │ • MCP Client │        └──────┬───────┘
           │      └──────┬───────┘               │
           │             │                       ▼
           │             ├─────────────┐    Active Window
           │             │             │    (Live Typing)
           │             ▼             ▼
           │       ┌──────────┐  ┌───────────────┐
           │       │ Memory   │  │ Bi-Directional│
           │       │ Manager  │  │ MCP Server    │
           │       └────┬─────┘  └──────┬────────┘
           │            │               │
           │      ┌─────┴─────┐         ▼
           │      │ SQLite    │    Cursor / VS Code
           │      │ Vector DB │
           │      └───────────┘
           ▼
      Session Coordinator
           │
           ├──────────────► Streaming Sentence Micro-Tokenizer
           │                         │
           │                         ▼
           │                    Piper TTS
           │                         │
           │                         ▼
           │                 Rust Playback Queue -> PipeWire Sink
           │
           ▼
     ┌────────────────────────────────────────────────────┐
     │               org.marina.Assistant                 │
     │                   D-Bus Bus                        │
     │  (Throttled state events & transcripts at 20-30Hz) │
     └───────────────┬───────────────────┬────────────────┘
                     │                   │
                 D-Bus │                   │ D-Bus
                     ▼                   ▼
          ┌──────────────────┐    ┌─────────────────────┐
          │ GNOME Shell      │    │ marina-hub          │
          │ Extension        │    │ GTK4 / Libadwaita   │
          │                  │    │                     │
          │ • Ambient Island │    │ • Full Conversation │
          │ • Zero Focus Grab│    │ • 1-Click Code Copy │
          │ • Auto-Fade Wave │    │ • Model Selector    │
          │ • Hot Actions    │    │ • Skill / MCP Config│
          └──────────────────┘    └─────────────────────┘
```

---

### 🔑 3. Key Architectural Decisions & Invariants

1. **Audio Plane Isolation**:
   * Audio samples and high-frequency audio frames **never traverse D-Bus**.
   * D-Bus only carries throttled, coalesced presentation signals (e.g. state changes, partial text tokens, and smoothed RMS level at 20–30 Hz).

2. **Zero-UI vs. On-Demand Hub Separation**:
   * The **Ambient Island** runs as a native GNOME Shell Extension actor with `reactive = false` (input pass-through), ensuring zero focus theft from active text editors or terminals.
   * The **Marina Hub** runs out-of-process as a standalone Libadwaita / GTK4 application that only launches/renders when requested by the user.

3. **Process Supervision & Fault Tolerance**:
   * `marinad` runs as a `systemd --user` service.
   * If GNOME Shell crashes or restarts, `marinad` and the audio pipeline continue running uninterrupted. When GNOME Shell restarts, the extension simply re-attaches to the D-Bus bus and queries current properties.

