Below is the architecture I would standardize on for MarinaAI. I would not turn MarinaAI into a general-purpose agent framework like Leon or a multi-process automation suite like CODEC. The architectural lesson from both is to make the control plane extensible while keeping the audio plane extremely small and deterministic.

I also verified the current MarinaAI repository: it is presently a relatively compact Python implementation with separate transcription, TTS, LLM/API, keyboard, and audio modules, and its README already defines the zero-UI GNOME/Wayland, D-Bus, local-first STT and streaming-TTS direction. 
GitHub
 Leon's current architecture explicitly uses Skills → Actions → Tools → Functions, native and SKILL.md agent skills, and layered memory; CODEC demonstrates the value of isolatable services, audited privileged operations, and MCP exposure. 
GitHub
+1

One important refinement: MCP should be treated as a control-plane protocol, never as part of the hard real-time audio path. The current MCP specification uses JSON-RPC and defines stdio and Streamable HTTP transports, with initialization/capability negotiation before normal operation. 
Model Context Protocol
+1

1. Refined MarinaAI Architecture
1.1 Architectural principles

I would establish these as non-negotiable invariants:

Audio never waits on AI.

AI never owns the audio callback.

D-Bus never blocks the audio callback.

MCP never blocks the assistant state machine.

Every asynchronous operation carries a generation ID.

Cancellation is monotonic and idempotent.

Only the orchestrator owns assistant state.

Skills never directly manipulate PipeWire.

External MCP tools are untrusted by default.

Local STT remains the default privacy boundary.

TTS begins as soon as a semantically complete sentence is available.

Zero-UI means zero primary UI, not zero observability.

That last point is important. A production daemon needs diagnostics, but diagnostics should live in journald, D-Bus properties/signals, structured logs and an optional GNOME indicator—not a permanent application window.

1.2 Master component diagram
                         ┌──────────────────────────────────────┐
                         │            USER / DESKTOP            │
                         │                                      │
                         │  Keyboard / Voice / Clipboard / IDE  │
                         └───────────────┬──────────────────────┘
                                         │
                  ┌──────────────────────┼────────────────────────┐
                  │                      │                        │
                  ▼                      ▼                        ▼
        ┌─────────────────┐    ┌──────────────────┐    ┌──────────────────┐
        │ GNOME Extension │    │ XDG Global       │    │ MCP Clients      │
        │ Top-Bar Status  │    │ Shortcuts Portal │    │ Cursor / VSCode   │
        │ Ambient Pill    │    │ Wayland          │    │ Claude / etc.     │
        └────────┬────────┘    └────────┬─────────┘    └────────┬─────────┘
                 │ D-Bus               │                        │
                 └─────────────────────┼────────────────────────┘
                                       ▼
                    ╔══════════════════════════════════════╗
                    ║       MARINAAI CONTROL PLANE        ║
                    ║                                      ║
                    ║       org.marina.Assistant           ║
                    ║                                      ║
                    ║  ┌────────────────────────────────┐  ║
                    ║  │ Deterministic State Machine    │  ║
                    ║  │                                │  ║
                    ║  │ IDLE → ARMED → LISTENING      │  ║
                    ║  │      → TRANSCRIBING           │  ║
                    ║  │      → THINKING               │  ║
                    ║  │      → SYNTHESIZING           │  ║
                    ║  │      → SPEAKING               │  ║
                    ║  │                                │  ║
                    ║  │ LIVE_DICTATING                │  ║
                    ║  │ CANCELLING                    │  ║
                    ║  └────────────────────────────────┘  ║
                    ║                                      ║
                    ║  Generation ID / Cancellation Token  ║
                    ║  Session Context / Event Bus         ║
                    ╚═══════════════╤══════════════════════╝
                                    │
          ┌─────────────────────────┼─────────────────────────┐
          │                         │                         │
          ▼                         ▼                         ▼
╔═══════════════════╗     ╔═══════════════════╗     ╔════════════════════╗
║ REAL-TIME AUDIO   ║     ║ INTELLIGENCE      ║     ║ SKILL / MCP        ║
║ PLANE             ║     ║ BRIDGE            ║     ║ CONTROL PLANE      ║
║                   ║     ║                   ║     ║                    ║
║ PipeWire          ║     ║ chatgpt-cli       ║     ║ Skill Registry     ║
║       │           ║     ║       │           ║     ║       │            ║
║ SPSC Ring Buffer  ║     ║ UDS Socket        ║     ║ SKILL.md Loader    ║
║       │           ║     ║       │           ║     ║       │            ║
║ Incremental VAD   ║     ║ ┌─────┼────────┐  ║     ║ Skills             ║
║       │           ║     ║ │     │        │  ║     ║       │            ║
║ whisper.cpp       ║     ║Groq OpenRouter Browser║  ║ Actions            ║
║       │           ║     ║ │     │        │  ║     ║       │            ║
║ partial/final STT ║     ║ └─────┼────────┘  ║     ║ Tools              ║
║                   ║     ║       │           ║     ║       │            ║
║ sentence tokenizer║     ║ Multi-Agent       ║     ║ Functions          ║
║       │           ║     ║ Review            ║     ║                    ║
║ Piper TTS         ║     ║                   ║     ║ MCP Server ◄───────╣
║       │           ║     ║ Streaming Tokens  ║     ║ MCP Client ───────►╣
║ PipeWire Output   ║     ╚═══════════════════╝     ╚════════════════════╝
╚═══════════════════╝
          │
          ▼
   ┌──────────────────────┐
   │ Desktop Integration  │
   │                      │
   │ D-Bus               │
   │ Wayland/X11 Input   │
   │ uinput/wtype/ydotool│
   │ Clipboard           │
   └──────────────────────┘

The key architectural boundary is:

                   HARD REAL-TIME                    SOFT REAL-TIME
             ────────────────────────             ────────────────────────


             PipeWire callback                     Orchestrator
             SPSC ring                             D-Bus
             VAD                                   MCP
             Audio framing                         LLM
             TTS audio output                      Skills
                                                   Memory
                                                   Desktop actions


                    NEVER CROSS THE BOUNDARY
2. Process Architecture

I recommend three processes, not one monolith and not CODEC's many-process swarm.

marinad
│
├── PID 1: marina-core
│   ├── state machine
│   ├── orchestration
│   ├── skills
│   ├── memory
│   ├── MCP server/client
│   └── D-Bus
│
├── PID 2: marina-audio
│   ├── PipeWire
│   ├── SPSC
│   ├── VAD
│   ├── whisper.cpp
│   ├── sentence tokenizer
│   └── Piper
│
└── PID 3: marina-input
    ├── uinput
    ├── wtype/ydotool
    ├── XTest
    └── clipboard integration

But this is a logical process model first, not necessarily three mandatory executables.

For the first production version:

marinad
  ├─ realtime audio thread
  ├─ STT worker
  ├─ TTS worker
  ├─ orchestrator thread
  ├─ D-Bus event loop
  └─ MCP event loop

is sufficient.

Move audio and input into separate processes only if profiling demonstrates that Python/FFI/library behavior threatens real-time guarantees.

3. Real-Time Audio Plane

This is the part I would rewrite most aggressively compared with the current repository.

The current MarinaAI implementation is Python-oriented—e.g. audio_recorder.py, transcriber.py, Piper/TTS and API modules—while the target architecture calls for Rust/PipeWire real-time processing. 
GitHub

3.1 Audio data path
PipeWire capture
      │
      ▼
┌──────────────────────────┐
│ RT audio callback        │
│                          │
│ no malloc                │
│ no locks                 │
│ no Python                │
│ no D-Bus                 │
│ no filesystem            │
│ no network               │
└────────────┬─────────────┘
             │
             ▼
       SPSC Ring Buffer
             │
             ├─────────────► VAD frames
             │
             ▼
       STT Frame Worker
             │
             ▼
        whisper.cpp
             │
             ├── partial transcript
             │
             └── final transcript
Ring buffer properties

Use:

Rust
struct AudioFrame {
    sequence: u64,
    timestamp_ns: u64,
    samples: [f32; FRAME_SAMPLES],
}

with:

Producer = PipeWire RT thread
Consumer = VAD/STT worker

Requirements:

single producer

single consumer

preallocated capacity

power-of-two size

atomic read/write indices

cache-line padding

no allocation

no mutex

overflow policy explicitly defined

Recommended:

48 kHz
mono
f32 internally
20 ms frame
960 samples/frame
ring capacity: 250–500 ms

The exact PipeWire quantum should remain configurable.

4. VAD Architecture

Do not make VAD a binary gate around entire recordings.

Use incremental VAD:

audio frame
    │
    ▼
energy / neural VAD
    │
    ├── speech begins
    │
    ├── speech continues
    │
    └── speech ends

Maintain:

pre_roll      = ~150–300 ms
speech
hangover      = ~300–700 ms
post_roll     = ~100–200 ms

This prevents the classic:

"Marina, what is the..."

becoming:

"Marina what is..."

because the first phonemes were clipped.

5. STT Contract

The audio layer should expose an interface like:

start_capture(generation)
audio_frame(...)
speech_started
partial_transcript(generation, text)
speech_ended
final_transcript(generation, text)
cancel(generation)

The STT implementation is replaceable:

              ┌──────────────┐
              │ STT Trait     │
              └──────┬───────┘
                     │
          ┌──────────┼──────────┐
          ▼          ▼          ▼
     whisper.cpp  faster-whisper Groq
       local          local       cloud

Default:

whisper.cpp / quantized local model

Optional:

Groq Whisper

The cloud adapter must require an explicit policy:

stt.cloud_enabled = false

and must never silently become the fallback.

6. Streaming Sentence Micro-Tokenizer

This should become its own deterministic library.

Input:

LLM token stream

Output:

SentenceChunk

Example:

"The process restarted. The next step is"
                         │
                         ▼
                SentenceChunk #1


"The process restarted."

Do not simply split on ..

Track:

abbreviations
decimal numbers
URLs
code blocks
Markdown fences
quotes
parentheses
ellipsis
bullet boundaries
newline boundaries

Interface:

push(token) -> Vec<SentenceChunk>
flush()     -> Vec<SentenceChunk>
reset()

This is directly aligned with MarinaAI's existing stated streaming-tokenizer design. 
GitHub

7. TTS Plane

TTS must be independently cancellable.

LLM token stream
       │
       ▼
Sentence tokenizer
       │
       ▼
TTS queue
       │
       ▼
Piper
       │
       ▼
PCM ring buffer
       │
       ▼
PipeWire output

Each audio segment carries:

generation_id
sentence_id

Therefore an old TTS segment can never accidentally play after a new query.

8. Deterministic State Machine

The canonical state graph should be:

                         ┌──────────────┐
                         │     IDLE     │
                         └──────┬───────┘
                                │ trigger
                                ▼
                         ┌──────────────┐
                         │    ARMED     │
                         └──────┬───────┘
                                │ speech
                                ▼
                         ┌──────────────┐
                         │  LISTENING   │
                         └──────┬───────┘
                                │ speech end
                                ▼
                       ┌─────────────────┐
                       │  TRANSCRIBING   │
                       └────────┬────────┘
                                │ transcript
                                ▼
                         ┌──────────────┐
                         │   THINKING   │
                         └──────┬───────┘
                                │ first sentence
                                ▼
                       ┌─────────────────┐
                       │  SYNTHESIZING  │
                       └────────┬────────┘
                                │ PCM
                                ▼
                         ┌──────────────┐
                         │   SPEAKING   │
                         └──────┬───────┘
                                │ finished
                                ▼
                              IDLE




F5 ─────────────────────────────► LIVE_DICTATING
                                  │
                                  │ F5 / cancel
                                  ▼
                                IDLE




Ctrl+Alt+E
    │
    ▼
CANCELLING
    │
    ├── cancel STT
    ├── cancel LLM
    ├── cancel TTS
    ├── purge queues
    ├── invalidate generation
    └── stop input injection
             │
             ▼
            IDLE
9. State Ownership

Only one component may mutate state:

AssistantStateMachine

Workers produce events.

They do not directly change state.

Audio Worker ──────┐
STT Worker ────────┤
LLM Worker ────────┼──► Event Queue ──► State Machine
TTS Worker ────────┤
MCP ───────────────┤
D-Bus ─────────────┘

This prevents the most dangerous class of bugs:

TTS thread thinks SPEAKING
LLM thread thinks THINKING
D-Bus thinks IDLE
10. Generation-Based Cancellation

Use:

Rust
static GENERATION_ID: AtomicU64;

Every interaction receives:

generation = GENERATION_ID.fetch_add(1, AcqRel) + 1

Each worker carries that generation.

Example:

generation 41
    │
    ├── STT
    ├── LLM
    └── TTS

Barge-in:

generation 41
       │
       ▼
cancel()
       │
       ├── cancelled = true
       │
       ├── generation = 42
       │
       ├── purge audio queue
       │
       ├── abort LLM stream
       │
       └── discard TTS

Every result must pass:

if event.generation != current_generation:
    discard(event)

This is more important than cancellation itself.

Even if an HTTP request cannot physically be stopped immediately, its output becomes harmless because it belongs to generation 41 while generation 42 is current.

11. Cancellation Ordering

Ctrl+Alt+E should execute:

1. Atomically advance generation.
2. Set cancellation flag.
3. Stop audio capture.
4. Stop accepting STT output.
5. Cancel LLM request.
6. Close/discard sentence tokenizer.
7. Purge TTS queue.
8. Stop PipeWire playback.
9. Stop live input injection.
10. Emit state=CANCELLING.
11. Transition to IDLE.
12. Clear cancelled flag for new generation.

Do not wait for workers to acknowledge cancellation before returning to the UI.

Barge-in is a latency-critical operation.

12. Concurrency Model

Recommended execution domains:

┌─────────────────────────────────────────────────────┐
│ REAL-TIME DOMAIN                                    │
│                                                     │
│ PipeWire callback                                   │
│   ↓                                                 │
│ SPSC producer                                       │
│                                                     │
│ NO blocking                                        │
└─────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────┐
│ AUDIO WORKER DOMAIN                                 │
│                                                     │
│ VAD / STT / TTS                                     │
│                                                     │
│ bounded queues                                      │
└─────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────┐
│ CONTROL DOMAIN                                      │
│                                                     │
│ state machine                                       │
│ D-Bus                                               │
│ MCP                                                 │
│ skills                                              │
│ memory                                              │
└─────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────┐
│ NETWORK DOMAIN                                      │
│                                                     │
│ Groq                                                │
│ OpenRouter                                          │
│ chatgpt-cli                                         │
│ browser automation                                  │
│ external MCP                                        │
└─────────────────────────────────────────────────────┘

The RT domain must never call into any of the other domains synchronously.

13. D-Bus Architecture

The D-Bus service should own:

org.marina.Assistant

at:

/org/marina/Assistant

Then expose specialized interfaces:

org.marina.Assistant
org.marina.Dictation
org.marina.MCP

Using D-Bus introspection XML is appropriate here; GDBus natively supports introspection XML and generated client/server bindings via gdbus-codegen. 
https://docs.gtk.org
+1

14. org.marina.Assistant

Core methods:

StartListening()
StopListening()
Cancel()
Toggle()
Ask(text)
Speak(text)
ClearContext()
GetStatus()
GetCapabilities()

Properties:

State
Generation
IsMuted
IsListening
ActiveModel
STTProvider
LLMProvider
TTSProvider

Signals:

StateChanged
TranscriptPartial
TranscriptFinal
ThinkingStarted
TextDelta
SentenceReady
SpeechStarted
SpeechFinished
Error
15. D-Bus Introspection XML

A production baseline:

XML
<?xml version="1.0" encoding="UTF-8"?>
<node>
  <interface name="org.marina.Assistant">


    <property name="State"
              type="s"
              access="read"/>


    <property name="Generation"
              type="t"
              access="read"/>


    <property name="IsListening"
              type="b"
              access="read"/>


    <property name="IsMuted"
              type="b"
              access="read"/>


    <property name="ActiveModel"
              type="s"
              access="read"/>


    <property name="STTProvider"
              type="s"
              access="read"/>


    <property name="LLMProvider"
              type="s"
              access="read"/>


    <property name="TTSProvider"
              type="s"
              access="read"/>


    <method name="Toggle"/>


    <method name="StartListening"/>


    <method name="StopListening"/>


    <method name="Cancel"/>


    <method name="Ask">
      <arg name="text" type="s" direction="in"/>
      <arg name="generation" type="t" direction="out"/>
    </method>


    <method name="Speak">
      <arg name="text" type="s" direction="in"/>
    </method>


    <method name="ClearContext"/>


    <method name="GetStatus">
      <arg name="status" type="a{sv}" direction="out"/>
    </method>


    <signal name="StateChanged">
      <arg name="state" type="s"/>
      <arg name="generation" type="t"/>
    </signal>


    <signal name="TranscriptPartial">
      <arg name="generation" type="t"/>
      <arg name="text" type="s"/>
    </signal>


    <signal name="TranscriptFinal">
      <arg name="generation" type="t"/>
      <arg name="text" type="s"/>
    </signal>


    <signal name="TextDelta">
      <arg name="generation" type="t"/>
      <arg name="text" type="s"/>
    </signal>


    <signal name="SentenceReady">
      <arg name="generation" type="t"/>
      <arg name="sentence_id" type="u"/>
      <arg name="text" type="s"/>
    </signal>


    <signal name="Error">
      <arg name="generation" type="t"/>
      <arg name="domain" type="s"/>
      <arg name="code" type="s"/>
      <arg name="message" type="s"/>
    </signal>


  </interface>
</node>
16. org.marina.Dictation

This should be deliberately separate because live dictation has different semantics from conversational voice.

XML
<interface name="org.marina.Dictation">


  <property name="Active"
            type="b"
            access="read"/>


  <property name="Target"
            type="s"
            access="read"/>


  <property name="Backend"
            type="s"
            access="read"/>


  <method name="Start">
    <arg name="mode" type="s" direction="in"/>
  </method>


  <method name="Stop"/>


  <method name="Cancel"/>


  <method name="InsertText">
    <arg name="text" type="s" direction="in"/>
  </method>


  <signal name="Started"/>


  <signal name="PartialText">
    <arg name="text" type="s"/>
  </signal>


  <signal name="Inserted">
    <arg name="text" type="s"/>
  </signal>


  <signal name="Stopped"/>


</interface>
17. org.marina.MCP

The D-Bus MCP interface is a local control surface, not a replacement for MCP itself.

XML
<interface name="org.marina.MCP">


  <property name="Enabled"
            type="b"
            access="read"/>


  <property name="SocketPath"
            type="s"
            access="read"/>


  <method name="ListTools">
    <arg name="tools" type="aa{sv}" direction="out"/>
  </method>


  <method name="EnableTool">
    <arg name="name" type="s" direction="in"/>
  </method>


  <method name="DisableTool">
    <arg name="name" type="s" direction="in"/>
  </method>


  <method name="ReloadSkills"/>


  <signal name="ToolsChanged"/>


  <signal name="ToolInvoked">
    <arg name="name" type="s"/>
    <arg name="request_id" type="s"/>
  </signal>


  <signal name="ToolCompleted">
    <arg name="name" type="s"/>
    <arg name="request_id" type="s"/>
    <arg name="success" type="b"/>
  </signal>


</interface>
18. Global Hotkeys

On Wayland, do not design around raw global keyboard grabs.

The preferred architecture is:

MarinaAI
    │
    ▼
org.freedesktop.portal.GlobalShortcuts
    │
    ▼
desktop portal backend
    │
    ▼
GNOME / compositor

The XDG Global Shortcuts portal is specifically intended to register shortcuts that activate regardless of application focus. 
Flatpak

Use:

Ctrl+Alt+R
Ctrl+Alt+E
F5

with the GNOME extension acting as an optional enhancement rather than the fundamental hotkey dependency.

That is crucial for preserving MarinaAI's zero-UI promise.

19. F5 Live Dictation

This deserves its own pipeline.

                    F5
                     │
                     ▼
              LIVE_DICTATING
                     │
                     ▼
               PipeWire mic
                     │
                     ▼
                    VAD
                     │
                     ▼
                streaming STT
                     │
                     ▼
               partial words
                     │
                     ▼
            text injection layer
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
       Wayland                 X11
          │                     │
   wtype/ydotool/uinput       XTest

Important distinction:

Do not inject every raw STT partial.

Otherwise:

"hello wor"
"hello world"
"hello world how"

can become duplicated text.

Instead maintain:

confirmed_text
pending_text

and only inject the delta:

previous = "hello wor"
current  = "hello world"


delta = "ld"

For a production-quality system, the injector needs an application-specific capability strategy because Wayland intentionally restricts arbitrary synthetic input. Prefer compositor/desktop-supported mechanisms where available; retain uinput/wtype/ydotool only as explicitly configured backends.

20. Skill Taxonomy

Adopt Leon's taxonomy almost verbatim, but make Marina's execution model stricter.

Skill
 │
 ├── Actions
 │     │
 │     ├── Tools
 │     │     │
 │     │     └── Functions
 │     │
 │     └── Policies
 │
 └── Metadata

Example:

clipboard
 ├── read
 │    └── get_clipboard()
 │
 ├── write
 │    └── set_clipboard()
 │
 └── clear
      └── clear_clipboard()

Another:

developer
 ├── inspect_git
 │    ├── git_status()
 │    └── git_diff()
 │
 ├── run_tests
 │    └── execute_command()
 │
 └── explain_build_failure
      ├── collect_logs()
      └── ask_llm()

Leon currently explicitly structures native skills around Skills → Actions → Tools → Functions, making this a useful conceptual import rather than copying Leon's entire runtime. 
GitHub

21. Skill Definition

Recommended directory:

skills/
├── clipboard/
│   ├── SKILL.md
│   └── skill.toml
│
├── desktop/
│   ├── SKILL.md
│   └── skill.toml
│
├── git/
│   ├── SKILL.md
│   └── skill.toml
│
└── browser/
    ├── SKILL.md
    └── skill.toml

SKILL.md is primarily semantic documentation/instructions.

skill.toml is the deterministic machine-readable contract.

22. Skill Manifest

Example:

TOML
id = "clipboard"
version = "1.0.0"
name = "Clipboard"
description = "Read and manipulate the active desktop clipboard."


trust = "local"
mcp_expose = true


[[actions]]
id = "read"
description = "Read the current clipboard."


[[actions.tools]]
name = "get_clipboard"
function = "clipboard.get"
side_effects = "none"


[[actions]]
id = "write"
description = "Replace clipboard contents."


[[actions.tools]]
name = "set_clipboard"
function = "clipboard.set"
side_effects = "mutating"
requires_confirmation = true
23. Tool Registry

Internally:

Rust
struct ToolDefinition {
    name: String,
    title: String,
    description: String,


    input_schema: JsonSchema,
    output_schema: Option<JsonSchema>,


    skill_id: String,
    action_id: String,
    function_id: String,


    trust: TrustLevel,
    side_effect: SideEffect,


    requires_confirmation: bool,
    timeout_ms: u64,


    supports_cancellation: bool,
    mcp_exposed: bool,
}

This lets MarinaAI expose only explicitly approved tools.

CODEC's current design is useful here: it uses explicit MCP opt-in for skills and validation limits on MCP calls rather than exposing everything automatically. 
GitHub

24. MCP Server Architecture

Use:

~/.local/run/marina/mcp.sock

or preferably a runtime-directory-derived path:

$XDG_RUNTIME_DIR/marina/mcp.sock

Permissions:

0600

Owner:

current user

No TCP listener for the local MCP surface.

Architecture:

Cursor / VS Code / Claude
          │
          │ JSON-RPC 2.0
          ▼
   Unix Domain Socket
          │
          ▼
┌─────────────────────┐
│ Marina MCP Server   │
│                     │
│ initialize          │
│ tools/list          │
│ tools/call          │
│ ping                │
│ notifications       │
└──────────┬──────────┘
           │
           ▼
      Tool Registry
           │
           ▼
       Skill Engine
           │
           ▼
   org.marina.Assistant

MCP's current specification requires initialization/capability negotiation and defines tools/list and tools/call for tool discovery/execution. 
Model Context Protocol
+1

25. MCP Initialization

Marina should identify itself as something like:

JSON
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {
      "tools": {
        "listChanged": true
      },
      "resources": {},
      "prompts": {}
    },
    "clientInfo": {
      "name": "cursor",
      "version": "..."
    }
  }
}

Marina responds with its server identity and capabilities.

Then:

JSON
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}

The ordering matters: MCP explicitly requires initialization before ordinary protocol operations. 
Model Context Protocol

26. MCP Tool Example

marina_speak:

JSON
{
  "name": "marina_speak",
  "title": "Speak Text",
  "description": "Speak text through MarinaAI's configured TTS backend.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "text": {
        "type": "string",
        "maxLength": 20000
      }
    },
    "required": ["text"]
  }
}

marina_dictate:

JSON
{
  "name": "marina_dictate",
  "title": "Dictate Text",
  "description": "Inject text into the active desktop input target.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "text": {
        "type": "string",
        "maxLength": 10000
      }
    },
    "required": ["text"]
  }
}

marina_get_clipboard:

JSON
{
  "name": "marina_get_clipboard",
  "description": "Read the current desktop clipboard.",
  "inputSchema": {
    "type": "object",
    "properties": {}
  }
}

marina_run_skill:

JSON
{
  "name": "marina_run_skill",
  "description": "Execute an explicitly enabled MarinaAI skill action.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "skill": {
        "type": "string"
      },
      "action": {
        "type": "string"
      },
      "arguments": {
        "type": "object"
      }
    },
    "required": [
      "skill",
      "action"
    ]
  }
}

MCP tool names should remain simple and deterministic; the current specification recommends unique names and ASCII letters/digits/underscore/hyphen/dot. 
Model Context Protocol

27. MCP tools/call
JSON
{
  "jsonrpc": "2.0",
  "id": 42,
  "method": "tools/call",
  "params": {
    "name": "marina_get_clipboard",
    "arguments": {}
  }
}

Execution:

MCP request
   │
   ▼
Schema validation
   │
   ▼
Permission policy
   │
   ▼
Skill/action lookup
   │
   ▼
Confirmation gate if required
   │
   ▼
Function execution
   │
   ▼
Structured MCP result

Never:

MCP → shell → arbitrary command

without an explicit policy boundary.

28. MCP Client

The reciprocal architecture:

                  MarinaAI
                     │
              MCP Client Manager
                     │
       ┌─────────────┼──────────────┐
       ▼             ▼              ▼
   GitHub MCP     Filesystem      Search
      server         server        server

A voice command:

"Marina, check my GitHub issues."

becomes:

STT
 ↓
LLM
 ↓
Skill Router
 ↓
MCP Client
 ↓
GitHub MCP
 ↓
result
 ↓
LLM synthesis
 ↓
sentence tokenizer
 ↓
Piper

This is where MarinaAI gets the strongest CODEC-style extensibility without importing CODEC's whole process architecture.

29. External MCP Trust Model

This needs to be stricter than ordinary skill execution.

Define:

LOCAL_TRUSTED
LOCAL_RESTRICTED
EXTERNAL_READONLY
EXTERNAL_MUTATING
EXTERNAL_PRIVILEGED

Default external MCP policy:

read-only
explicit allowlist
bounded timeout
bounded result size
no credential exposure
no filesystem escape
no arbitrary shell

And:

MCP result ≠ trusted instruction

This distinction is critical because external MCP data can contain prompt injection.

The MCP specification itself emphasizes explicit consent, data privacy, tool safety and treating tool metadata as untrusted unless the server is trusted. 
Model Context Protocol
+1

30. Layered Memory

Adopt Leon's three-level concept:

                 MEMORY
                    │
       ┌────────────┼─────────────┐
       ▼            ▼             ▼
   Durable       Session       Semantic
 Preferences     Context       Retrieval
       │            │             │
     SQLite       RAM          SQLite FTS/
                                 vector
Durable

Examples:

preferred_voice
preferred_language
preferred_model
coding_style
default_tts_speed
hotkey_preferences

Never store secrets here.

Session
current conversation
current task
current clipboard context
recent tool outputs
current generation
Semantic
past useful interactions
project facts
user-approved memories
documentation

I would start with SQLite FTS5 before introducing a dedicated vector database.

31. Memory Policy

The LLM must not directly write durable memory.

Instead:

LLM
 │
 ▼
memory_candidate
 │
 ▼
policy filter
 │
 ├── reject
 ├── session only
 └── durable

Example:

"Remember that I prefer Rust examples."

→ durable.

But:

"My GitHub token is abc..."

→ never memory.

32. Intelligence Bridge

Use a strict provider interface:

trait IntelligenceProvider {
    stream(request) -> TokenStream
    cancel(generation)
}

Adapters:

                 IntelligenceProvider
                         │
       ┌─────────────────┼──────────────────┐
       ▼                 ▼                  ▼
 chatgpt-cli UDS       Groq            OpenRouter
       │
       ├──────────────► Browser fallback
       │
       └──────────────► Multi-agent review

The provider should emit a normalized stream:

TextDelta
ToolCall
ToolResult
Usage
Completed
Error

The rest of MarinaAI should not care whether the response came from Groq, OpenRouter or browser automation.

33. chatgpt-cli UDS

Keep this bridge outside the state machine.

Marina Core
    │
    │ JSON request
    ▼
/run/user/.../chatgpt-cli.sock
    │
    ▼
chatgpt-cli

This is preferable to embedding provider-specific API logic throughout Marina.

Provider selection becomes:

provider = Router.select(policy, request)

with policies such as:

LOCAL_ONLY
LOW_LATENCY
BEST_REASONING
NO_API_KEY
CODE_REVIEW
MULTI_AGENT
34. Multi-Agent Review

Make this an ordinary skill:

skill: review
action: multi_agent

Pipeline:

                 user request
                      │
                      ▼
               Review Coordinator
                      │
       ┌──────────────┼──────────────┐
       ▼              ▼              ▼
   Security        Performance      Correctness
   specialist      specialist       specialist
       │              │              │
       └──────────────┼──────────────┘
                      ▼
                  Adjudicator
                      │
                      ▼
               Executive answer

Crucially, this should never execute synchronously on the audio thread.

35. GNOME Extension

The GNOME extension should be deliberately thin.

GNOME Extension
      │
      │ D-Bus
      ▼
org.marina.Assistant

Its responsibilities:

✓ status indicator
✓ listening animation
✓ speaking animation
✓ model selector
✓ microphone/privacy indicator
✓ error indicator
✓ optional settings

Not:

✗ STT
✗ TTS
✗ LLM
✗ skill execution
✗ MCP
✗ state machine

The extension is a view/controller, not the assistant.

36. Top-Bar State Representation

Suggested states:

IDLE
  ●


ARMED
  ◉


LISTENING
  ◉ )))


TRANSCRIBING
  ◌


THINKING
  ⋯


SYNTHESIZING
  ◌ →


SPEAKING
  )))


LIVE_DICTATING
  ⇢


CANCELLING
  ×

The GNOME UI should derive entirely from D-Bus state.

37. Security Architecture

The security boundary should look like:

                   USER
                     │
                     ▼
               Intent / Voice
                     │
                     ▼
               Marina Router
                     │
        ┌────────────┼─────────────┐
        ▼            ▼             ▼
      Local        Skill         MCP
      tools       registry       client
        │            │             │
        ▼            ▼             ▼
     trusted      policy        untrusted
        │            │             │
        └────────────┼─────────────┘
                     ▼
                Permission
                   Gate
                     │
                     ▼
                  Action

Categories:

READ_ONLY
LOW_RISK_WRITE
HIGH_RISK_WRITE
PRIVILEGED
DESTRUCTIVE
NETWORK

Confirmation should be required for:

rm
git push
sudo
package installation
sending email
external network mutation
credential access
destructive filesystem operations

Voice alone should not silently authorize privileged operations.

38. Audit Log

Use:

~/.local/state/marina/audit.jsonl

Every tool execution:

JSON
{
  "timestamp": "...",
  "generation": 182,
  "source": "voice",
  "skill": "git",
  "action": "status",
  "tool": "git_status",
  "risk": "read_only",
  "success": true,
  "duration_ms": 82
}

For privacy, redact:

tokens
passwords
cookies
authorization headers
raw audio
private clipboard content

unless explicitly configured otherwise.

39. Error Domains

Do not return arbitrary strings internally.

Define:

AudioError
STTError
TTSError
LLMError
MCPError
SkillError
PermissionError
InputError
MemoryError
DesktopError

Then map them outward:

internal error
     │
     ├── D-Bus error name
     ├── MCP error
     └── user-facing explanation
40. Observability

Use structured journald logging:

marina.audio
marina.stt
marina.llm
marina.tts
marina.mcp
marina.skills
marina.desktop
marina.state

Every interaction should have:

session_id
generation_id
request_id

Example:

session=9c4...
generation=183
request=llm-772

This makes race conditions diagnosable.

41. Performance Budgets

Define explicit SLOs.

Audio
PipeWire callback:
    < 1 ms processing budget


Ring enqueue:
    < 50 µs target


Barge-in:
    < 20 ms target
Voice
hotkey → recording:
    < 50 ms


speech → partial STT:
    < 250 ms target


LLM first token:
    < 300 ms target where provider allows


first complete sentence:
    < 500 ms target


TTFA:
    < 200–400 ms target

The exact TTFA target depends heavily on model/provider and sentence length; do not make "sub-200 ms" a correctness invariant. Make it a performance objective.

42. Memory/CPU Budgets

For idle Marina:

CPU:
    near-zero except event loops


GPU:
    zero when not doing local STT/model work


RAM:
    bounded and configurable

The biggest architectural rule:

Do not keep a giant LLM runtime resident
just because Marina is idle.

Local whisper model loading can be policy-controlled:

always_loaded
lazy_load
unload_after_idle
43. Recommended Repository Structure

I would evolve the repository toward:

MarinaAI/
│
├── crates/
│   ├── marina-audio/
│   │   ├── pipewire/
│   │   ├── ring/
│   │   ├── vad/
│   │   ├── stt/
│   │   ├── tokenizer/
│   │   └── tts/
│   │
│   ├── marina-core/
│   │   ├── state/
│   │   ├── events/
│   │   ├── cancellation/
│   │   ├── orchestration/
│   │   └── providers/
│   │
│   ├── marina-desktop/
│   │   ├── dbus/
│   │   ├── wayland/
│   │   ├── x11/
│   │   ├── clipboard/
│   │   └── input/
│   │
│   ├── marina-skills/
│   │   ├── registry/
│   │   ├── loader/
│   │   ├── executor/
│   │   └── policy/
│   │
│   ├── marina-mcp/
│   │   ├── server/
│   │   ├── client/
│   │   ├── transport/
│   │   └── schema/
│   │
│   └── marina-memory/
│
├── skills/
│   ├── clipboard/
│   ├── desktop/
│   ├── git/
│   └── browser/
│
├── gnome-extension/
│
├── configs/
│
├── tests/
│   ├── realtime/
│   ├── state/
│   ├── cancellation/
│   ├── dbus/
│   ├── mcp/
│   └── skills/
│
└── docs/
    ├── ARCHITECTURE.md
    ├── SECURITY.md
    ├── D-BUS.md
    ├── MCP.md
    └── REALTIME.md

A gradual Rust migration is preferable to rewriting everything simultaneously.

44. Step-by-Step Production Roadmap
Phase 0 — Architecture Freeze

Goal: establish contracts before implementation.

 Freeze state machine.

 Freeze event types.

 Freeze generation/cancellation semantics.

 Freeze D-Bus interface.

 Freeze skill manifest.

 Freeze MCP exposure policy.

 Define performance budgets.

 Define security/risk levels.

Deliverable:

docs/ARCHITECTURE.md
docs/STATE_MACHINE.md
docs/SECURITY.md
Phase 1 — Rust Audio Core

Replace:

Python recorder

with:

Rust + PipeWire + SPSC

Implement:

 PipeWire capture.

 preallocated ring.

 RT-safe callback.

 VAD.

 WAV/debug capture adapter.

 cancellation.

 latency instrumentation.

Do not implement MCP yet.

Exit criterion: sustained capture with zero RT allocation/lock violations.

Phase 2 — Local STT

Implement:

whisper.cpp adapter

Add:

 streaming/partial transcription.

 final transcription.

 model loading policy.

 generation tagging.

 STT cancellation.

 VAD integration.

Exit criterion:

audio → partial transcript → final transcript

with no UI dependency.

Phase 3 — TTS Streaming

Implement:

sentence tokenizer
        ↓
Piper
        ↓
PipeWire output

Add:

 sentence boundary parser.

 streaming TTS.

 audio queue.

 generation IDs.

 immediate cancellation.

 playback telemetry.

Exit criterion:

LLM stream → first sentence → audible output

without waiting for complete response.

Phase 4 — Deterministic State Machine

Implement:

IDLE
ARMED
LISTENING
TRANSCRIBING
THINKING
SYNTHESIZING
SPEAKING
LIVE_DICTATING
CANCELLING

Add:

 event queue.

 state transition table.

 generation ID.

 cancellation token.

 stale-event rejection.

 queue purge.

Then build a fuzz test:

random event sequence
+
random cancellation timing
=
must never reach invalid state

This is one of the highest-value tests in the project.

Phase 5 — D-Bus

Implement:

org.marina.Assistant
org.marina.Dictation
org.marina.MCP

Generate bindings from introspection XML with GDBus tooling where appropriate. 
https://docs.gtk.org

Add:

 properties.

 methods.

 signals.

 error domains.

 permission checks.

Exit criterion:

Bash
gdbus introspect ...

shows a complete stable interface.

Phase 6 — GNOME / Wayland Integration

Implement:

 XDG Global Shortcuts.

 GNOME top-bar indicator.

 state visualization.

 model selector.

 privacy indicator.

 barge-in indicator.

Keep the extension thin.

The XDG portal is the correct architectural abstraction for global shortcuts on Wayland rather than assuming X11-style global keyboard interception. 
Flatpak

Phase 7 — Live Dictation

Implement:

F5
 ↓
LIVE_DICTATING
 ↓
streaming STT
 ↓
confirmed/pending text
 ↓
delta injection

Backends:

Wayland:
    wtype
    ydotool
    uinput


X11:
    XTest

Add:

 focused-window detection strategy.

 delta reconciliation.

 IME-aware behavior where possible.

 cancellation.

 top-bar pill.

 backend capability detection.

Phase 8 — Skill Registry

Implement:

Skills
  ↓
Actions
  ↓
Tools
  ↓
Functions

Add:

 manifest parser.

 SKILL.md.

 versioning.

 schema validation.

 permissions.

 timeouts.

 cancellation.

 audit logging.

Start with:

clipboard
desktop
filesystem-read
git
Phase 9 — Layered Memory

Implement:

SQLite
 ├── durable_preferences
 ├── sessions
 ├── messages
 └── memories

Start with:

SQLite + FTS5

Then add embeddings only when real retrieval requirements justify it.

Phase 10 — MCP Server

Implement in this order:

Unix socket
     ↓
JSON-RPC framing
     ↓
initialize
     ↓
notifications/initialized
     ↓
tools/list
     ↓
tools/call
     ↓
cancellation
     ↓
logging

MCP's standard transport model is JSON-RPC over stdio or Streamable HTTP; the Unix-domain-socket transport should therefore be treated as a Marina local transport adapter, while preserving MCP's protocol semantics. 
Model Context Protocol
+1

For maximum compatibility, also consider providing:

marina-mcp-stdio

as a tiny executable:

Claude/Cursor
     │
     ▼
marina-mcp-stdio
     │
     ▼
UDS
     │
     ▼
marinad

This is arguably better than expecting every MCP client to understand a custom Unix socket.

Phase 11 — MCP Client

Implement:

MCP connection manager
     │
     ├── GitHub
     ├── filesystem
     ├── search
     └── databases

Add:

 server configuration.

 capability discovery.

 tool discovery.

 schema validation.

 timeout.

 cancellation.

 trust policy.

 result-size limits.

 prompt-injection isolation.

Phase 12 — Intelligence Bridge

Normalize:

Groq
OpenRouter
chatgpt-cli
Browser

behind:

IntelligenceProvider

Then implement:

provider router
fallback policy
multi-agent review
Phase 13 — Production Hardening

Finally:

 systemd user service.

 watchdog.

 journald logging.

 crash recovery.

 configuration migration.

 model integrity checks.

 permissions.

 audit log.

 resource limits.

 security tests.

 MCP fuzzing.

 D-Bus fuzzing.

 state-machine fuzzing.

 audio stress testing.

 suspend/resume testing.

 PipeWire device hotplug testing.

 Wayland/X11 compatibility testing.

45. Testing Strategy

The most important tests are not ordinary unit tests.

State-machine property tests

Generate:

Start
Stop
Cancel
SpeechStarted
SpeechEnded
STTComplete
LLMDelta
TTSComplete
F5

in arbitrary order.

Invariant:

invalid transition = impossible
Generation tests

Simulate:

generation 10 starts
generation 11 starts
generation 10 LLM response arrives

Expected:

generation 10 response discarded
TTS race test
TTS(100)
cancel
TTS(101)
late PCM(100)

Expected:

PCM(100) never reaches speaker
MCP security tests

Attempt:

oversized arguments
invalid JSON
unknown tool
schema mismatch
path traversal
shell injection
recursive MCP call
slow server
malicious tool description
prompt injection in tool result

All must terminate safely.

46. The Most Important Architectural Decision

I would explicitly define MarinaAI as:

                 ┌──────────────────────────┐
                 │      MARINAAI             │
                 │                          │
                 │  REAL-TIME-FIRST         │
                 │  DESKTOP-NATIVE          │
                 │  LOCAL-FIRST             │
                 │  EXTENSIBLE              │
                 └────────────┬─────────────┘
                              │
              ┌───────────────┴───────────────┐
              │                               │
        HARD REAL-TIME                  SOFT REAL-TIME
              │                               │
        Audio Plane                    Intelligence Plane
              │                               │
       deterministic                    probabilistic
       bounded                         networked
       cancellable                     extensible
       lock-free                       MCP/skills

That distinction should become the project's central architectural identity.

Leon demonstrates the value of structured skills, tools, context and layered memory. 
GitHub
 CODEC demonstrates the usefulness of explicit MCP exposure, isolated components and security/audit boundaries. 
GitHub
 MarinaAI should absorb those control-plane ideas while deliberately rejecting their temptation toward a large general-purpose agent runtime.

47. Final Target Architecture

The resulting system can be summarized as:

                         ┌───────────────────────────┐
                         │        LINUX DESKTOP      │
                         └─────────────┬─────────────┘
                                       │
                ┌──────────────────────┼──────────────────────┐
                │                      │                      │
             Hotkeys                GNOME                  MCP
                │                   Panel               Clients
                ▼                      │                      │
        ┌───────────────┐              │                      │
        │ XDG Portal    │              │                      │
        └───────┬───────┘              │                      │
                └──────────────────────┼──────────────────────┘
                                       ▼
                         ╔═══════════════════════════╗
                         ║      MARINA CORE          ║
                         ║                           ║
                         ║ org.marina.Assistant      ║
                         ║                           ║
                         ║ State Machine             ║
                         ║ Generation Controller     ║
                         ║ Skill Router              ║
                         ║ Memory                    ║
                         ║ Permission Policy         ║
                         ╚═══════╤═════════╤═════════╝
                                 │         │
                     ┌───────────┘         └────────────┐
                     ▼                                  ▼
          ╔═══════════════════╗               ╔══════════════════╗
          ║ REAL-TIME AUDIO   ║               ║ INTELLIGENCE     ║
          ║                   ║               ║                  ║
          ║ PipeWire          ║               ║ chatgpt-cli      ║
          ║ SPSC              ║               ║ Groq             ║
          ║ VAD               ║               ║ OpenRouter       ║
          ║ whisper.cpp       ║               ║ Browser          ║
          ║ tokenizer         ║               ║ Multi-Agent      ║
          ║ Piper             ║               ║                  ║
          ╚═══════════════════╝               ╚════════╤═════════╝
                                                       │
                                                       ▼
                                            ╔══════════════════╗
                                            ║ SKILL / MCP      ║
                                            ║                  ║
                                            ║ Skills            ║
                                            ║ Actions           ║
                                            ║ Tools             ║
                                            ║ Functions         ║
                                            ║ SKILL.md          ║
                                            ║ MCP Server        ║
                                            ║ MCP Client        ║
                                            ╚════════╤═════════╝
                                                     │
                                                     ▼
                                           ┌──────────────────┐
                                           │ Desktop Actions  │
                                           │ Clipboard        │
                                           │ Live Typing      │
                                           │ Files            │
                                           │ Git              │
                                           │ Browser          │
                                           └──────────────────┘
The resulting design has five clean contracts
1. Audio Contract
   PipeWire ↔ RT engine


2. Assistant Contract
   Event → deterministic state machine


3. Desktop Contract
   D-Bus ↔ GNOME/Wayland/X11


4. Skill Contract
   Skill → Action → Tool → Function


5. Intelligence Contract
   normalized streaming provider API

And MCP becomes the sixth contract:

MCP ↔ Skills / Desktop / Intelligence

rather than becoming a seventh competing orchestration system.

That is the architecture I would use as the MarinaAI master architecture baseline: a very small, deterministic real-time kernel surrounded by a modular desktop/control plane. It preserves MarinaAI's defining advantage—ambient, zero-UI, low-latency interaction—while acquiring the extensibility of Leon and CODEC without inheriting their architectural gravity.