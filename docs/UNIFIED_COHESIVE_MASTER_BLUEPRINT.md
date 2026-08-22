MarinaAI Unified Master Blueprint

I reviewed the current MarinaAI repository
 as the implementation baseline. The repository already has the conceptual pieces—local-first Whisper transcription, Piper TTS, multi-provider intelligence, GNOME/D-Bus integration, hotkeys, and streaming sentence synthesis—but the current codebase is still substantially Python-oriented. The architecture below should therefore be treated as the target production architecture, with Rust becoming the real-time substrate and Python remaining outside the hard-real-time boundary. 
GitHub

The most important architectural refinement is this:

D-Bus is a control/state-notification plane, never the real-time media plane.

Audio samples, waveform data, and high-frequency timing must never traverse D-Bus. The audio plane communicates with the daemon through lock-free queues/shared memory; the daemon publishes coalesced semantic state over D-Bus.

1. Unified Architectural Model

Marina should be organized into five planes:

Plane	Responsibility	Latency target
RT Media Plane	PipeWire capture/playback, VAD, audio queues, barge-in	<10 ms scheduling
Interaction Plane	STT, TTS, dictation, session state	10–100 ms
Intelligence Plane	LLM routing, agents, memory, MCP	50 ms–seconds
Presentation Plane	D-Bus, GNOME Island, Hub	16–100 ms
Persistence Plane	SQLite, vector DB, artifacts, configuration	asynchronous

This creates a very strong dependency rule:

                 ┌──────────────────────────────────────┐
                 │          PRESENTATION PLANE          │
                 │                                      │
                 │ GNOME Shell       Libadwaita Hub    │
                 │ Ambient Island       marina-hub      │
                 └──────────────┬───────────────┬───────┘
                                │ D-Bus          │ D-Bus
                                ▼                ▼
                 ┌──────────────────────────────────────┐
                 │        INTERACTION / IPC PLANE       │
                 │                                      │
                 │       org.marina.Assistant           │
                 │       session D-Bus service          │
                 └──────────────────┬───────────────────┘
                                    │
                                    │ bounded events
                                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         MARINAD USER SERVICE                         │
│                                                                      │
│  ┌─────────────┐   ┌───────────────┐   ┌─────────────────────────┐ │
│  │ State       │   │ Intelligence  │   │ Memory / Config         │ │
│  │ Coordinator │──▶│ Orchestrator  │──▶│ Manager                 │ │
│  └──────┬──────┘   └───────┬───────┘   └─────────────────────────┘ │
│         │                   │                                        │
│         │                   ├──── Provider Router                   │
│         │                   ├──── Specialist Agents                 │
│         │                   ├──── EvidenceGraph                     │
│         │                   └──── MCP Client                         │
│         │                                                            │
│         ├──── STT Worker                                             │
│         ├──── TTS Worker                                             │
│         └──── Dictation Worker                                       │
└──────────────────────┬───────────────────────────────────────────────┘
                       │
             LOCK-FREE IPC / SHARED MEMORY
                       │
                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         RUST AUDIO PLANE                             │
│                                                                      │
│  PipeWire Capture → VAD → SPSC PCM Queue → STT input                │
│                                                                      │
│  TTS PCM Queue ← Piper ← sentence stream                            │
│                    │                                                 │
│                    ▼                                                 │
│              PipeWire Playback                                      │
│                                                                      │
│  Atomic generation_id ────────► immediate cancellation               │
└──────────────────────────────────────────────────────────────────────┘
                       │
                       ▼
              Linux PipeWire graph
                       │
                microphone / DAC

The architectural boundary is deliberately asymmetric:

PipeWire/Rust
      │
      │ high-frequency media
      ▼
bounded lock-free queues
      │
      │ semantic events
      ▼
marinad
      │
      │ low-frequency presentation events
      ▼
D-Bus
      │
      ├───────────────► GNOME Shell Extension
      │
      └───────────────► marina-hub
2. Exact End-to-End Topology

Here is the more complete topology including external intelligence and MCP.

                                   USER
                                    │
                     ┌──────────────┴──────────────┐
                     │                             │
              microphone                    keyboard/hotkey
                     │                             │
                     ▼                             ▼
              ┌────────────┐              XDG Global Shortcuts
              │  PipeWire  │                       │
              └─────┬──────┘                       │
                    │                               │
              RT audio frames                       │
                    │                               │
                    ▼                               │
       ╔══════════════════════════════╗             │
       ║      RUST RT AUDIO PLANE     ║◄────────────┘
       ║                              ║
       ║ PipeWire callback            ║
       ║ VAD                          ║
       ║ RMS                          ║
       ║ SPSC PCM queues              ║
       ║ generation_id                ║
       ║ playback scheduler           ║
       ╚══════════════╤═══════════════╝
                      │
             bounded lock-free queues
                      │
                      ▼
              ┌─────────────────┐
              │    marinad      │
              │ systemd user    │
              │ service         │
              └────────┬────────┘
                       │
           ┌───────────┼──────────────────────────┐
           │           │                          │
           ▼           ▼                          ▼
      ┌─────────┐ ┌──────────────┐        ┌──────────────┐
      │ STT     │ │ Orchestrator │        │ Dictation    │
      │ worker  │ │              │        │ subsystem    │
      │whisper  │ │ session FSM  │        │              │
      └────┬────┘ │ provider     │        │ uinput       │
           │      │ router       │        │ wtype        │
           │      │ agents       │        │ ydotool      │
           │      │ MCP          │        └──────┬───────┘
           │      └──────┬───────┘               │
           │             │                       ▼
           │             │                  Active window
           │             │
           │             ├─────────────┐
           │             │             │
           │             ▼             ▼
           │       ┌──────────┐  ┌───────────────┐
           │       │ Memory   │  │ Provider      │
           │       │ Manager  │  │ Router        │
           │       └────┬─────┘  └──────┬────────┘
           │            │               │
           │      ┌─────┴─────┐         ├──── Groq
           │      │           │         ├──── OpenRouter
           │      ▼           ▼         └──── Browser fallback
           │   SQLite       Vector DB
           │
           ▼
      partial/final transcript
           │
           ▼
      Session Coordinator
           │
           ├──────────────► sentence micro-tokenizer
           │                         │
           │                         ▼
           │                       Piper
           │                         │
           │                         ▼
           │                 TTS PCM queue
           │                         │
           │                         ▼
           │                   Rust audio plane
           │
           ▼
     ┌────────────────────────────────────────────────────┐
     │               org.marina.Assistant                  │
     │                   D-Bus service                     │
     │                                                    │
     │ Methods: commands/config/query                     │
     │ Signals: state/transcript/progress                 │
     │ Properties: current snapshot                       │
     └───────────────┬───────────────────┬────────────────┘
                     │                   │
                 D-Bus │                   │ D-Bus
                     ▼                   ▼
          ┌──────────────────┐    ┌─────────────────────┐
          │ GNOME Shell      │    │ marina-hub          │
          │ Extension        │    │ GTK4/Libadwaita     │
          │                  │    │                     │
          │ Ambient Island   │    │ Conversation        │
          │ Top-bar status   │    │ EvidenceGraph       │
          │ Hot affordances  │    │ Model selector      │
          └──────────────────┘    │ Skills/MCP          │
                                  │ History              │
                                  └─────────────────────┘




                     MCP BIDIRECTIONAL PLANE


                         ┌───────────────┐
                         │   marinad     │
                         └───────┬───────┘
                                 │
                    ┌────────────┴────────────┐
                    │                         │
                MCP Client                MCP Server
                    │                         │
                    ▼                         ▼
          external MCP servers       Cursor / VS Code
          tools / resources          / other MCP clients

This topology makes marinad the single authoritative coordinator.

The Shell Extension and Hub are clients. They do not own assistant state.

3. The Most Important Boundary: RT Audio vs. marinad

The PipeWire callback must be considered hostile territory from a conventional application-engineering perspective.

Inside the RT callback:

Allowed:

fixed-size stack operations

atomics

lock-free SPSC enqueue/dequeue

preallocated buffers

integer arithmetic

bounded DSP

reading immutable configuration

writing telemetry into preallocated structures

Forbidden:

malloc/free

Rust Mutex

Python

D-Bus

SQLite

logging

network calls

filesystem access

dynamic strings

blocking syscalls

LLM calls

arbitrary async runtimes

The callback should conceptually be:

PipeWire callback
      │
      ├── copy/transform PCM into preallocated SPSC buffer
      │
      ├── calculate RMS/VAD telemetry
      │
      ├── observe generation_id
      │
      └── enqueue/dequeue audio

Nothing more.

Audio-plane contract
AudioPlane::capture_frame()
AudioPlane::playback_frame()
AudioPlane::set_generation(u64)
AudioPlane::current_generation() -> u64
AudioPlane::telemetry_snapshot() -> AudioTelemetry

AudioTelemetry should be a fixed-size structure, for example:

timestamp_ns
rms
peak
vad_state
capture_overrun
playback_underrun
generation_id
device_id

The daemon samples this structure rather than asking the RT thread to communicate with D-Bus.

4. Unified State Machine

I would not simply merge all states into one giant enum.

That creates state explosion.

Instead use orthogonal state dimensions.

Assistant lifecycle state
IDLE
  │
  ▼
LISTENING
  │
  ├──── cancel ────► CANCELLED ───► IDLE
  │
  ▼
THINKING
  │
  ├──── cancel ────► CANCELLED
  │
  ▼
SPEAKING
  │
  ├──── barge-in ──► CANCELLED
  │
  ▼
IDLE

Dictation is a mode, not necessarily another lifecycle state:

                    ┌──────────────┐
                    │ Assistant    │
                    │ lifecycle    │
                    └──────┬───────┘
                           │
                 ┌─────────┴─────────┐
                 ▼                   ▼
            conversational       DICTATION MODE

That avoids awkward combinations such as:

DICTATING + THINKING + SPEAKING

which become semantically unclear.

5. Presentation State Should Be Derived

The UI should never independently decide what Marina's state means.

Instead:

Canonical Assistant State
          │
          ▼
Presentation Projection
          │
     ┌────┴────┐
     ▼         ▼
Ambient HUD   Hub

For example:

Canonical state	Ambient Island	Hub
IDLE	tiny dormant dot	idle
LISTENING	audio-reactive pill	live transcript
THINKING	pulsing ring	streaming response
SPEAKING	waveform	response + playback
DICTATION	transcript pill	dictation monitor
CANCELLED	brief red/amber pulse	cancellation event

This is a critical distinction:

The HUD is a projection of state, not a second state machine.

6. Event Bus Design

Define an internal typed event bus inside marinad.

For example:

AssistantEvent
├── LifecycleChanged
├── TranscriptPartial
├── TranscriptFinal
├── ResponseDelta
├── SentenceReady
├── TTSStarted
├── TTSProgress
├── PlaybackEnded
├── AudioTelemetry
├── DictationText
├── ConfigChanged
├── SkillChanged
├── MCPActivity
├── AgentStarted
├── AgentCompleted
├── EvidenceGraphUpdated
└── Error

But not every event goes to D-Bus.

Use three event classes.

Class A — semantic events

Send directly over D-Bus:

LifecycleChanged
TranscriptFinal
ResponseDelta
TTSStarted
PlaybackEnded
DictationText
ConfigChanged
Error
Class B — coalesced telemetry

Sample/coalesce:

Audio RMS
VAD probability
TTS playback position
STT confidence

Recommended publication rates:

RMS:              20–30 Hz
waveform envelope: 20–30 Hz
TTS progress:     10–20 Hz
partial STT:       event-driven, throttled ~10–20 Hz
Class C — private high-frequency data

Never send through D-Bus:

raw PCM
FFT bins
audio waveform samples
individual audio frames
microsecond timing

If the UI ever needs richer visualization, use:

D-Bus → shared-memory/memfd descriptor

rather than:

D-Bus → thousands of floating-point samples

But initially, RMS + peak + a tiny envelope is sufficient.

7. D-Bus Interface

The canonical service should be:

org.marina.Assistant

with an object such as:

/org/marina/Assistant

and interfaces along these lines:

org.marina.Assistant.Control
org.marina.Assistant.State
org.marina.Assistant.Configuration
org.marina.Assistant.Memory
org.marina.Assistant.Skills
org.marina.Assistant.MCP
Control methods
StartListening()
StopListening()
Cancel()
OpenHub()
StartDictation()
StopDictation()
ClearSession()
State properties
State
GenerationId
SessionId
Listening
Speaking
Dictating
CurrentProvider
CurrentModel
Signals
StateChanged(state, generation_id)


TranscriptDelta(
    session_id,
    generation_id,
    sequence,
    text,
    final
)


ResponseDelta(
    session_id,
    generation_id,
    sequence,
    text
)


AudioTelemetry(
    generation_id,
    rms,
    peak,
    vad
)


TTSProgress(
    generation_id,
    sequence,
    progress
)


Error(
    generation_id,
    code,
    message
)

The sequence field matters.

It gives clients a deterministic way to reject stale events.

8. Generation IDs Make Barge-In Deterministic

This should be one of Marina's strongest invariants.

Every interaction gets:

generation_id: AtomicU64

Suppose Marina is speaking:

generation = 41

The user presses cancel.

The coordinator executes:

generation_id.fetch_add(1)

Now:

generation = 42

Every downstream worker checks:

if my_generation != current_generation:
    discard()

So even if an old LLM response arrives:

LLM response generation 41
             │
             ▼
current generation = 42
             │
             ▼
          DISCARD

Likewise:

old Piper audio → generation 41 → discarded
old TTS queue   → generation 41 → purged
old transcript → generation 41 → ignored
old D-Bus event → generation 41 → ignored by clients

This eliminates an entire class of race conditions.

9. Streaming STT Without D-Bus Saturation

Do not emit:

word 1
word 2
word 3
word 4
...

as individual D-Bus signals.

Instead maintain:

TranscriptAccumulator

and publish deltas at a bounded cadence.

Example:

STT internal:
"I want Marina to open..."
"I want Marina to open the..."
"I want Marina to open the terminal..."


             │
             │ 15 Hz maximum
             ▼


D-Bus:
TranscriptDelta(sequence=31, text="I want Marina to open the terminal...")

Clients replace their displayed partial transcript.

This means D-Bus carries state deltas, not an audio transcription firehose.

10. Audio RMS Distribution

The RT thread calculates RMS:

PipeWire callback
      │
      ▼
atomic/preallocated telemetry
      │
      ▼
marinad telemetry sampler
      │
      │ 20–30 Hz
      ▼
D-Bus AudioTelemetry
      │
      ├────────────► Ambient Island
      │
      └────────────► Hub

The HUD then performs local animation:

RMS value
   │
   ▼
exponential smoothing
   │
   ▼
Clutter animation

Do not ask D-Bus to produce animation frames.

That would invert the architecture.

11. Ambient Island Architecture

The Shell Extension should be deliberately stupid.

It should know:

state
rms
transcript
error
hub-open state

It should not know:

which LLM was selected internally
how Piper works
how Whisper works
how memory retrieval works
how MCP works
how agents are adjudicated

Its job is:

D-Bus state
    ↓
visual projection
    ↓
user gesture
    ↓
D-Bus command
Wayland behavior

The island should use:

Main.layoutManager.addChrome()

and carefully manage:

reactive
can_focus
track_hover

The key interaction principle is:

large transparent surface
        │
        ├── non-reactive
        │
        ▼
desktop continues receiving input


small island surface
        │
        └── reactive

This preserves the "zero focus theft" experience.

12. Hub Architecture

marina-hub is an ordinary GTK4/Libadwaita process.

It should not link against the internal orchestrator.

Its dependency should be:

GTK4
  │
Libadwaita
  │
D-Bus client
  │
org.marina.Assistant

This is important for crash isolation.

If Hub crashes:

marinad continues
audio continues
STT continues
MCP continues
HUD continues

and vice versa.

The Hub can reconnect and retrieve the authoritative snapshot.

13. Snapshot + Event Model

Every UI client should use:

Connect
   ↓
GetSnapshot()
   ↓
subscribe to signals

rather than trying to reconstruct state from events.

For example:

GetSnapshot()


{
    session_id,
    generation_id,
    lifecycle_state,
    dictation_mode,
    transcript,
    response,
    provider,
    model,
    tts_progress
}

Then:

signals → incremental updates

This solves GNOME Shell restart elegantly.

14. GNOME Shell Restart Recovery

Suppose GNOME crashes/restarts.

The sequence becomes:

GNOME Shell dies
      │
      ├── marinad unaffected
      ├── audio unaffected
      ├── LLM request unaffected
      └── session state preserved
                │
                ▼
          GNOME restarts
                │
                ▼
        Shell extension loads
                │
                ▼
       D-Bus reconnect
                │
                ▼
          GetSnapshot()
                │
                ▼
          rebuild island

The Shell Extension is therefore ephemeral by design.

It has no authoritative state.

15. Configuration Synchronization

Do not allow:

CLI → writes config file
Hub → writes config file
daemon → writes config file

That creates split-brain configuration.

Instead:

                 ┌──────────────┐
CLI ────────────►│              │
Hub ────────────►│   marinad    │
Shell ──────────►│ Config API   │
                 └──────┬───────┘
                        │
                        ▼
                    SQLite

marinad is the single configuration writer.

SQLite becomes the durable source of truth.

16. Configuration Versioning

Every configuration object gets:

revision: u64

Conceptually:

Config {
    revision: 182,
    provider: "groq",
    model: "...",
    voice_speed: 1.05,
    hotkeys: {...},
    enabled_skills: [...]
}

Update:

SetConfig(expected_revision=182, changes)

If current revision is still 182:

transaction
    update
    revision = 183
commit

Otherwise:

Conflict

After commit:

ConfigChanged(revision=183)

Every client refreshes.

This gives you transactional configuration without distributed configuration machinery.

17. Memory Architecture

Use three explicit tiers.

                 ┌────────────────────────┐
                 │     Current Session    │
                 │        RAM             │
                 └───────────┬────────────┘
                             │
                    conversation events
                             │
                             ▼
                 ┌────────────────────────┐
                 │      SQLite Durable     │
                 │ preferences/history/meta│
                 └───────────┬────────────┘
                             │
                       embeddings
                             │
                             ▼
                 ┌────────────────────────┐
                 │ Vector Semantic Index   │
                 │ memories/artifacts      │
                 └────────────────────────┘
Session RAM

Optimized for:

current conversation
partial transcripts
active artifacts
current EvidenceGraph
current generation
SQLite

Stores:

sessions
messages
preferences
configuration
skills
MCP registrations
artifacts
tool executions
EvidenceGraph metadata
Vector store

Stores:

semantic memory
past conversations
code artifacts
documents
knowledge chunks
18. Memory Must Be Event-Sourced Enough for the UI

The Hub should not have a separate history database.

Instead:

marinad
   │
   ├── session event
   ├── SQLite transaction
   └── vector indexing job

The Hub asks:

ListSessions()
GetSession(session_id)
GetMessages(session_id)
GetEvidenceGraph(session_id)
GetArtifact(artifact_id)

Therefore:

voice experience
       │
       └──── same session store ──── Hub experience

There is only one history.

19. Intelligence Orchestrator

The orchestrator should have this structure:

                 User Intent
                     │
                     ▼
             Intent Normalizer
                     │
                     ▼
              Policy Engine
                     │
                     ▼
              Task Planner
                     │
          ┌──────────┼───────────┐
          ▼          ▼           ▼
       Provider    Agents       Tools
       Router      Review       MCP
          │          │           │
          └──────────┼───────────┘
                     ▼
                Adjudicator
                     │
                     ▼
              EvidenceGraph
                     │
                     ▼
               Response Stream

The specialist agents should never directly control UI or audio.

They produce structured results:

AgentResult {
    agent_id
    claims[]
    evidence[]
    confidence
    recommendations[]
}

The orchestrator turns those into the final answer.

20. Provider Router

Treat providers as interchangeable execution backends:

Provider
├── Groq
├── OpenRouter
├── Local LLM
└── BrowserChatGPT

The router owns:

latency budget
availability
cost policy
privacy policy
model capability
context window
streaming support

For example:

local/private task
       │
       ▼
local model


fast cloud task
       │
       ▼
Groq


model-specific task
       │
       ▼
OpenRouter


last-resort compatibility
       │
       ▼
browser fallback

The existing repository already describes Groq, OpenRouter and browser-based ChatGPT fallback as its multi-provider architecture. 
GitHub

21. Skills Architecture

Use:

Skill
 └── Actions
      └── Tools
           └── Functions

with a stable manifest:

skill/
    SKILL.md
    manifest.toml
    actions/
    tools/

The orchestrator should discover skills dynamically.

Crucially:

A Skill is metadata + policy + capabilities, not a process.

A Tool invocation goes through:

Policy
  ↓
Permission
  ↓
Execution
  ↓
Audit
  ↓
EvidenceGraph

That makes MCP and local skills converge on the same execution model.

22. MCP Bidirectional Architecture

Marina should have two MCP personalities.

Marina as MCP Client
marinad
   │
   ├── MCP server A
   ├── MCP server B
   └── MCP server C

External tools become Marina capabilities.

Marina as MCP Server
Cursor
VS Code
other MCP client
       │
       ▼
MCP protocol
       │
       ▼
Marina MCP server
       │
       ▼
Capability broker
       │
       ├── Skills
       ├── Desktop tools
       ├── memory
       ├── artifacts
       └── assistant actions

This is much cleaner than making every application understand Marina's internal APIs.

23. MCP Must Not Bypass the Orchestrator

A major security rule:

MCP Client
    ↓
MCP Server
    ↓
Capability Broker
    ↓
Policy / Permission
    ↓
Orchestrator
    ↓
Tool

Never:

MCP → arbitrary Python function

Every externally exposed operation gets:

capability ID
permission
arguments schema
audit record
generation/session context
24. Process Model

I recommend three primary processes, plus the GNOME extension.

systemd --user
      │
      └── marinad.service
              │
              └── marinad
                   ├── Rust audio subsystem
                   ├── STT workers
                   ├── TTS workers
                   ├── orchestrator
                   ├── memory
                   ├── MCP server
                   └── D-Bus service




gnome-shell
      │
      └── Marina Shell Extension




user launches
      │
      └── marina-hub

Do not initially split every subsystem into a separate process.

That would turn a desktop application into a miniature distributed system unnecessarily.

25. Rust/Python Boundary

A very clean target is:

                 marinad
                    │
        ┌───────────┴───────────┐
        │                       │
   Rust core                Python/other
        │                       │
   audio + IPC             intelligence
   RT workers              integrations
   queues                  MCP

But even better:

Rust:
    PipeWire
    audio scheduler
    VAD
    queues
    generation cancellation
    uinput/dictation primitives


High-level runtime:
    STT orchestration
    LLM
    agents
    memory
    MCP
    configuration

The repository currently relies heavily on Python components including audio_recorder.py, transcriber.py, TTS.py, chat_completions.py, and main.py; the migration should therefore be incremental rather than a rewrite-first strategy. 
GitHub

26. Systemd User Service

Conceptually:

marinad.service


[Unit]
After=pipewire.service
After=pipewire-pulse.service
After=graphical-session.target


[Service]
ExecStart=...
Restart=on-failure
RestartSec=1

The exact unit should also use appropriate:

Environment
TimeoutStopSec
KillMode
NoNewPrivileges

and only the permissions actually required.

The service should own:

PID
D-Bus name
lock/state
SQLite writer
MCP listener
audio coordination
27. Crash Recovery
marinad crashes

systemd:

Restart=on-failure

On restart:

load SQLite
      ↓
increment boot/session epoch
      ↓
reinitialize PipeWire
      ↓
reclaim D-Bus name
      ↓
restore configuration
      ↓
start IDLE

Do not attempt to resume an interrupted speech generation.

Any in-flight generation is invalidated.

28. Lock Cleanup

Avoid filesystem lock files wherever possible.

Use:

D-Bus well-known name

as the singleton mechanism.

For example:

org.marina.Assistant

If another daemon already owns it:

exit / activate existing instance

This is substantially safer than:

/tmp/marina.lock

which can become stale.

29. Audio Device Disconnect

This should be treated as a recoverable subsystem failure.

PipeWire device disappears
          │
          ▼
AudioPlane = DEGRADED
          │
          ├── stop playback safely
          ├── stop capture
          ├── preserve session
          └── emit AudioDeviceLost
                         │
                         ▼
                  Ambient Island
                    amber state

When PipeWire exposes a replacement/default device:

device available
      │
      ▼
reinitialize audio graph
      │
      ▼
AudioPlane = READY

The rest of Marina should remain operational.

The user can still:

type
use Hub
use MCP
inspect history
change configuration

even with audio unavailable.

30. Graceful Degradation Matrix
Failure	Result
PipeWire unavailable	Voice disabled; text/MCP continue
Microphone disconnect	Listening disabled; Hub continues
Piper failure	Text response continues; no audio
STT failure	Text input still works
Groq unavailable	Router selects fallback
OpenRouter unavailable	Another provider selected
Browser fallback fails	explicit provider error
Vector DB unavailable	SQLite/session memory continue
Hub crashes	daemon + HUD continue
GNOME Shell restarts	HUD reconnects
MCP server crashes	capability removed/retried
D-Bus temporarily unavailable	daemon remains authoritative

That is the essence of graceful degradation.

31. Hub/CLI/Extension Configuration Contract

All frontends should implement:

GET snapshot
SUBSCRIBE changes
CALL mutation

Never:

read internal database directly

So:

CLI ──────────┐
              │
Hub ──────────┼──► D-Bus ───► marinad ───► SQLite
              │
Shell ────────┘

The daemon owns serialization.

32. Latency Budget

A practical voice path should look like:

Hotkey
  │
  ├── ~1–5 ms trigger
  │
  ▼
PipeWire capture
  │
  ├── ~10 ms frames
  │
  ▼
VAD
  │
  ├── ~10–30 ms
  │
  ▼
Streaming Whisper
  │
  ├── tens of ms depending on model/hardware
  │
  ▼
LLM first token
  │
  ├── provider-dependent
  │
  ▼
sentence boundary
  │
  ▼
Piper
  │
  ▼
PipeWire playback

The architecture should optimize time to first useful audio, not full response completion.

That is exactly why your sentence micro-tokenizer is important: the current MarinaAI design already explicitly targets streaming sentence synthesis rather than waiting for the entire LLM response. 
GitHub

33. Unified Event Flow: Example

User says:

"Marina, explain this function."

The entire flow is:

MIC
 │
 ▼
PipeWire
 │
 ▼
Rust VAD
 │
 ▼
SPSC PCM queue
 │
 ▼
Whisper worker
 │
 ├── TranscriptDelta
 │
 ▼
marinad
 │
 ▼
Intent / context resolver
 │
 ▼
clipboard/context acquisition
 │
 ▼
Provider Router
 │
 ▼
LLM streaming
 │
 ├── ResponseDelta
 │
 ├── SentenceReady
 │
 ▼
Piper
 │
 ▼
TTS PCM queue
 │
 ▼
PipeWire
 │
 ▼
Speaker




Meanwhile:


marinad
 │
 ▼
D-Bus
 ├─────────────► GNOME Island
 │                    │
 │                    └── Listening → Thinking → Speaking
 │
 └─────────────► Hub
                      │
                      └── transcript + response + progress

No UI operation blocks the audio path.

34. Barge-In Example

User interrupts Marina halfway through speaking.

Speaking generation = 87


User presses Cancel
       │
       ▼
Control.Cancel()
       │
       ▼
generation_id = 88
       │
       ├──────────► purge TTS queue
       │
       ├──────────► cancel provider stream
       │
       ├──────────► cancel Piper generation
       │
       └──────────► emit CANCELLED
                              │
                              ▼
                         D-Bus clients

An old packet arrives:

generation 87

and is rejected.

This is superior to trying to coordinate cancellation through multiple mutexes and cancellation tokens.

35. EvidenceGraph as a First-Class Object

The EvidenceGraph should exist independently of presentation.

Task
 │
 ├── Claim A
 │    ├── Agent Security
 │    └── Evidence 1
 │
 ├── Claim B
 │    ├── Agent Performance
 │    └── Evidence 2
 │
 └── Claim C
      └── Agent Architecture

Persist:

graph_id
node_id
edge_id
claim
evidence
agent
confidence
source
timestamp

Then both:

voice answer

and:

Hub DAG inspector

are merely different projections of the same graph.

36. Definitive Architectural Contracts
A. Audio Plane ↔ Core Orchestrator

Direction: bounded lock-free IPC.

Audio plane owns:

PCM capture
PCM playback
VAD telemetry
RMS
generation cancellation
device state

Core owns:

STT
TTS scheduling
conversation state
LLM

Rules:

NO D-BUS
NO Python
NO blocking
NO allocation
NO mutex
inside RT callback.
B. Orchestrator ↔ D-Bus

D-Bus is:

control + snapshot + semantic event transport

Not:

audio transport

Orchestrator guarantees:

monotonic generation_id
monotonic event sequence
bounded telemetry frequency
authoritative snapshot
C. D-Bus ↔ GNOME Ambient Overlay

HUD is:

stateless presentation client

It:

subscribes
renders
sends commands
reconnects
requests snapshot

It does not:

persist state
run LLMs
run STT
access SQLite
control PipeWire
D. D-Bus ↔ Libadwaita Hub

Hub is:

full-featured presentation client

It can:

query history
query EvidenceGraph
change configuration
manage skills
manage MCP
inspect sessions

but all mutations go through the daemon.

E. Orchestrator ↔ MCP

MCP is normalized into the same capability model as native Skills.

MCP Tool
   ↓
Capability
   ↓
Permission
   ↓
Policy
   ↓
Execution
   ↓
Audit
   ↓
EvidenceGraph

Marina can therefore both:

consume external MCP capabilities

and:

expose Marina capabilities through MCP

without creating a second execution architecture.

37. Recommended Repository Structure

I would evolve the current repository toward something like:

MarinaAI/
├── crates/
│   ├── marina-audio/
│   │   ├── pipewire.rs
│   │   ├── vad.rs
│   │   ├── ring.rs
│   │   ├── playback.rs
│   │   └── generation.rs
│   │
│   ├── marina-dictation/
│   ├── marina-input/
│   └── marina-protocol/
│
├── marinad/
│   ├── orchestrator/
│   ├── providers/
│   ├── agents/
│   ├── memory/
│   ├── skills/
│   ├── mcp/
│   ├── config/
│   ├── session/
│   └── dbus/
│
├── gnome-extension/
│   ├── extension.js
│   ├── ambient-island.js
│   └── dbus-client.js
│
├── marina-hub/
│   ├── application
│   ├── windows
│   ├── conversation
│   ├── evidence
│   └── dbus
│
├── skills/
│   ├── ...
│   └── SKILL.md
│
├── systemd/
│   └── marinad.service
│
└── docs/
    └── architecture/

This also gives you a migration path from the current Python files rather than requiring a flag-day rewrite.

38. The Final Mental Model

The entire architecture can ultimately be reduced to this:

                         ┌───────────────────────┐
                         │       USER            │
                         └───────────┬───────────┘
                                     │
                      voice / text / hotkey / UI
                                     │
                                     ▼
                    ╔════════════════════════════╗
                    ║        MARINAD             ║
                    ║                            ║
                    ║  "The single source of     ║
                    ║   truth and coordinator"    ║
                    ╚═══════╤══════════╤═════════╝
                            │          │
                 ┌──────────┘          └───────────┐
                 ▼                                  ▼
        ╔════════════════╗                 ╔════════════════╗
        ║  RT AUDIO      ║                 ║ INTELLIGENCE   ║
        ║                ║                 ║                ║
        ║ PipeWire       ║                 ║ LLMs           ║
        ║ VAD            ║                 ║ Agents         ║
        ║ STT/TTS queues ║                 ║ Memory         ║
        ║ generation ID  ║                 ║ MCP            ║
        ╚════════════════╝                 ╚════════════════╝
                            │
                            │ semantic state
                            ▼
                   ╔════════════════════╗
                   ║      D-BUS         ║
                   ║                    ║
                   ║ Control            ║
                   ║ Snapshot           ║
                   ║ Notifications      ║
                   ╚══════╤═══════╤═════╝
                          │       │
                   ┌──────┘       └──────┐
                   ▼                     ▼
             GNOME Island           Marina Hub
             "ambient"              "intentional"

And the governing principles should be:

marinad owns truth.

Rust owns hard real-time audio.

D-Bus carries semantic state, never media.

The HUD is a projection, not a controller.

The Hub is a client, not a second brain.

SQLite is the durable configuration/history authority.

RAM is the active-session authority.

Vector retrieval is an acceleration/index layer, not the canonical store.

generation_id is the universal stale-work cancellation primitive.

MCP and Skills converge on one capability/policy/execution model.

Every frontend reconnects through GetSnapshot().

Every non-audio subsystem must be allowed to fail without killing the audio plane.

That yields the architectural identity you are aiming for:

Marina is one daemon with a hard real-time nervous system, an asynchronous intelligence brain, a transactional memory, and two interchangeable visual surfaces.

The Ephemeral Island makes Marina feel ambient; the Hub makes Marina inspectable and controllable; D-Bus makes the surfaces replaceable; and the Rust audio plane + generation protocol makes the entire experience deterministic under interruption.