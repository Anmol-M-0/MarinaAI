Below is a Principal/Staff-level architecture review, but with one important qualification: I checked the current repositories rather than treating every architectural assertion in the prompt as already-verified fact. This matters particularly for MarinaAI: its current public README clearly documents local Faster-Whisper, streaming sentence/TTS behavior, GNOME/Wayland integration, multi-provider LLMs, and barge-in, while the more elaborate Rust/PipeWire/SPSC/EvidenceGraph architecture described in your prompt appears to be at least partly an architectural direction/blueprint rather than something I can independently verify as the complete current implementation. 
GitHub
+1

The three projects are therefore best understood as three different layers of the personal-AI design space, rather than three direct competitors:

Leon = assistant platform/runtime

CODEC = operating-system/workstation control plane

MarinaAI = low-latency ambient human-computer interface

1. Executive architectural verdict
Project	Best characterization	Primary moat
Leon	Modular personal-agent platform	Skills/tools/context/memory + deterministic/agentic execution
CODEC	AI-native workstation operating layer	Deep OS control + voice + vision + MCP + autonomous workflows
MarinaAI	Ambient real-time desktop copilot	Local-first voice + ultra-low-latency interaction + Linux/GNOME integration

The architectural distinction is profound.

Leon asks: “How do I make an AI assistant capable, extensible and controllable?”

CODEC asks: “How do I turn the operating system into an AI-controlled workstation?”

MarinaAI asks: “How do I make interacting with an AI feel like another instantaneous desktop primitive?”

That last distinction is MarinaAI's strongest strategic opportunity.

Leon is broad. CODEC is deep. MarinaAI can become fast and ambient.

2. Ecosystem positioning
Leon — the assistant platform

Leon GitHub repository

Leon is fundamentally a general-purpose assistant runtime.

Its current 2.0 development branch explicitly separates:

smart execution

deterministic controlled execution

stepwise agent execution

and structures capabilities through:

Skills → Actions → Tools → Functions → Binaries

It also introduces layered memory, environment context, a self-model and bounded proactive behavior. 
GitHub

Persona

Leon is optimized for:

developers

power users

assistant-framework builders

people wanting to add capabilities

users who want local/remote model flexibility

Design philosophy

Capability composability over OS immersion.

Leon treats the operating system as an environment containing tools.

That is a very different philosophy from CODEC.

Core UX

The mental model is:

"Tell my assistant what I want; it figures out whether this is a deterministic skill or an agentic task."

This is excellent for extensibility.

It is less differentiated as a real-time voice interface.

3. CODEC — the AI workstation

CODEC GitHub repository

CODEC is much more ambitious from an OS integration perspective.

The project explicitly describes itself as a macOS AI workstation and combines voice, screen understanding, mouse control, system-wide contextual actions, agent crews, MCP and persistent memory. 
GitHub

The important architectural insight is that CODEC does not merely expose tools to an LLM.

It attempts to make:

the computer itself an AI-accessible tool surface.

That is a much stronger proposition.

Persona

Best suited for:

macOS power users

developers

knowledge workers

automation-heavy users

users who want hands-free computer control

UX

The user does not think:

"Which skill should I invoke?"

They think:

"Click that button."

or:

"Write this into the current application."

or:

"Research this and create the document."

That is much closer to an AI operating environment.

4. MarinaAI — ambient desktop intelligence

MarinaAI GitHub repository

MarinaAI's current README is unusually clear about its UX thesis:

zero-UI ambient desktop AI.

It is triggered through global shortcuts, optionally binds clipboard context, performs local-first speech recognition, streams model output through sentence boundaries into TTS, and integrates with GNOME/Wayland. 
GitHub

This is not really competing with CODEC feature-for-feature.

It is competing on interaction latency and interaction friction.

Persona

MarinaAI is particularly compelling for:

Linux/GNOME users

keyboard-driven users

developers

terminal-heavy workflows

privacy-sensitive users

people who dislike chat windows

people who want AI available without changing applications

Design philosophy

The assistant should disappear.

That is potentially MarinaAI's most defensible product philosophy.

5. Runtime and concurrency architecture
Leon: event-driven orchestration

Leon has a Node.js/TypeScript core with Python bridges/services and native binaries. The current repository describes server/ as the main runtime for routing, memory, context and execution, with Python services in tcp_server/ and bridges between runtimes. 
GitHub

Conceptually:

             ┌───────────────┐
             │ Web / Client  │
             └───────┬───────┘
                     │
              Node/TS Runtime
                     │
       ┌─────────────┼─────────────┐
       │             │             │
    Routing        Memory       Context
       │             │             │
       └─────────────┼─────────────┘
                     │
              Skill / Agent
                     │
          ┌──────────┼──────────┐
          │          │          │
        Tools     Bridges    Binaries
Advantages

excellent I/O orchestration

enormous ecosystem

easy HTTP/Web integration

good developer ergonomics

natural async execution model

clean separation between orchestration and native tools

Weakness

Node is not where you want your hard-real-time audio path.

That is not a criticism of Node. It is simply the wrong execution substrate for deterministic audio scheduling.

Leon therefore makes more sense as:

control plane + agent runtime

rather than:

real-time interaction plane.

6. CODEC: process-isolated Python architecture

CODEC takes a surprisingly Unix-like approach.

The repository describes a swarm of small Python processes supervised by PM2, with responsibilities split between services and coordination via local files/HTTP rather than a shared in-memory bus. 
GitHub

Conceptually:

                ┌───────────┐
                │  User     │
                └─────┬─────┘
                      │
       ┌──────────────┼───────────────┐
       │              │               │
    Voice          Dashboard         MCP
       │              │               │
       └──────────────┼───────────────┘
                      │
                CODEC Core
                      │
        ┌─────────────┼──────────────┐
        │             │              │
      Skills        Agents         Memory
        │             │              │
        └─────────────┼──────────────┘
                      │
               OS / Applications
Advantages

Process isolation is extremely useful for an assistant.

If the vision process crashes:

voice does not necessarily have to crash.

If the dashboard dies:

the core can remain operational.

This creates a crude but effective fault-containment architecture.

Disadvantages

The price is distributed-system complexity on one machine:

process startup

serialization

IPC

state synchronization

race conditions

orphan processes

version skew

operational debugging

The CODEC repository itself contains substantial lifecycle, concurrency, audit, sandbox and retry machinery—evidence of exactly this complexity. 
GitHub

Principal-level assessment

CODEC's architecture is excellent for feature isolation, but I would not copy its "many Python daemons" strategy wholesale into MarinaAI.

MarinaAI should instead use:

one real-time core + isolated heavyweight workers

rather than:

everything as a daemon.

7. MarinaAI: real-time architecture

This is where MarinaAI has the most interesting potential.

The current public implementation is Python-centric, with separate modules for audio recording, transcription, LLM streaming and TTS; the repository also contains explicit architecture/overhaul documents describing the proposed Rust/PipeWire/GNOME direction. 
GitHub

If the Rust/PipeWire architecture in your brief becomes the actual production architecture, the correct division is:

                 ┌─────────────────────┐
                 │ GNOME / Wayland     │
                 └──────────┬──────────┘
                            │
                       D-Bus / Portal
                            │
                    ┌───────▼───────┐
                    │ Rust Control  │
                    │ + RT Runtime  │
                    └───────┬───────┘
                            │
            ┌───────────────┼────────────────┐
            │               │                │
        PipeWire          SPSC           IPC/API
        Audio Plane       Queues             │
            │               │                │
       ┌────▼────┐      ┌───▼────┐      Python/LLM
       │ Mic I/O │      │ Events │       Workers
       └─────────┘      └────────┘

This is the right general architecture.

Why?

Audio has very different requirements from agent orchestration.

The audio subsystem wants:

bounded latency

predictable scheduling

minimal allocations

no blocking

deterministic buffers

cancellation

backpressure

explicit ownership

The LLM subsystem wants:

asynchronous I/O

retries

provider switching

long-running requests

streaming

network access

These should not live in the same concurrency domain.

8. Voice/audio comparison

This is one of the clearest differentiators.

Dimension	Leon	CODEC	MarinaAI
STT	Capability exists	Whisper	Faster-Whisper / whisper.cpp
Local STT	Yes	Yes	Core design principle
Streaming voice	Available capability	Yes	First-class
TTS	Supported	Kokoro	Piper/OpenAI
TTFA optimization	Moderate	Good	Primary architectural concern
Barge-in	Agent/voice capability	Voice interrupt detection	Explicit cancellation primitive
Dictation	Capability	Major feature	Clipboard/voice workflow
Real-time audio architecture	General assistant	Process-oriented	RT-oriented
Best use	Assistant voice	Workstation voice	Ambient conversation

MarinaAI's documented pipeline is particularly interesting:

STT
 ↓
LLM SSE
 ↓
sentence boundary detector
 ↓
TTS immediately
 ↓
audio playback

rather than:

STT
 ↓
wait for entire LLM response
 ↓
TTS
 ↓
play

The repository explicitly describes a sliding-window sentence parser and streaming Piper synthesis intended to reduce TTFA. 
GitHub

That is the correct optimization target.

9. Important distinction: TTFT vs TTFA

MarinaAI's architecture should explicitly separate these metrics.

TTFT

Time to First Token

voice ends
   ↓
STT
   ↓
LLM
   ↓
first token
TTFA

Time to First Audio

voice ends
   ↓
STT
   ↓
LLM tokens
   ↓
sentence boundary
   ↓
TTS
   ↓
first playable audio

For an assistant, TTFA is much closer to perceived responsiveness.

A system producing 200 tokens/sec can still feel slow if it waits for 30 seconds of text before synthesis.

Conversely:

8–15 tokens + a sentence boundary + immediate TTS

can feel almost conversational.

That should become one of MarinaAI's core performance metrics.

10. Barge-in

MarinaAI gets this conceptually right.

The current README explicitly defines:

Ctrl+Alt+E

as an immediate barge-in/cancel operation that stops recording, cancels LLM streaming and purges TTS audio. 
GitHub

This should eventually become a single cancellation token propagated through the entire execution graph:

CancellationToken
       │
       ├── STT
       ├── LLM HTTP stream
       ├── sentence buffer
       ├── TTS synthesis
       ├── audio queue
       └── playback

That is substantially better than implementing cancellation independently in each subsystem.

11. Computer-use architecture
Leon

Leon primarily thinks in terms of tools and skills.

This is safer and more deterministic.

Example:

"Turn Bluetooth off"
        ↓
skill
        ↓
action
        ↓
tool
        ↓
OS function

rather than asking an LLM to visually discover the UI.

This is one of Leon's strongest architectural choices. 
GitHub

CODEC

CODEC goes substantially further.

Its vision mouse system:

screenshot
    ↓
UI vision model
    ↓
target coordinates
    ↓
mouse movement
    ↓
click

means the assistant can interact with applications without requiring a purpose-built API for every application. The repository specifically describes local UI-TARS-based coordinate detection and pyautogui mouse interaction. 
GitHub

This is extremely powerful.

But it is also inherently less deterministic.

A semantic API:

click_button("submit")

is safer than:

click(x=847, y=613)

Vision should therefore be the fallback interaction mechanism, not the primary mechanism.

12. MarinaAI's opportunity on Linux

MarinaAI should exploit the Linux desktop's native primitives:

GNOME
 │
 ├── Shell extension
 │
 ├── D-Bus
 │
 ├── XDG portals
 │
 ├── clipboard
 │
 ├── PipeWire
 │
 └── application APIs

The current repository already documents the GNOME top-bar extension, org.marina.Assistant, and the XDG global-shortcuts portal. 
GitHub

The strategic hierarchy should be:

Level 1 — native semantic APIs

D-Bus / application APIs / portals.

Level 2 — accessibility semantics

AT-SPI where appropriate.

Level 3 — browser automation

CDP / WebDriver.

Level 4 — vision

Screenshot → UI model → coordinate action.

That gives MarinaAI the same generality as CODEC without making vision its default control mechanism.

13. Agent execution
Leon: hierarchical capability model

Leon has probably the cleanest conceptual abstraction:

Skill
 └── Action
      └── Tool
           └── Function
                └── Binary

This provides capability decomposition.

It also allows the system to distinguish:

what the assistant knows how to do

what action is being executed

which tool implements it

what primitive actually performs the operation

That is excellent architecture for a growing assistant.

Leon additionally supports SKILL.md agent workflows. 
GitHub

Recommendation

MarinaAI should absolutely steal this concept.

Not the exact implementation.

The abstraction.

14. CODEC: agents as products

CODEC's 12 agent crews are more application-oriented.

Examples include:

research

competitor analysis

trip planning

email handling

code review

data analysis

meeting summarization

The architecture therefore says:

"An agent is an autonomous workflow capable of producing a business outcome."

That is excellent for end-user automation.

Its runtime also incorporates state, audit events, consent, step budgets and scheduling. 
GitHub

Strength

Very tangible autonomous workflows.

Weakness

The architecture can become workflow-centric rather than capability-centric.

That can create duplication.

15. MarinaAI's multi-agent review model

MarinaAI's current README describes concurrent specialist reviews for things such as security and performance, producing an adjudicated action plan. 
GitHub

That is fundamentally different from CODEC's "agent crew" approach.

It is closer to:

                 Input
                   │
          ┌────────┼─────────┐
          ↓        ↓         ↓
       Security Performance Architecture
          │        │         │
          └────────┼─────────┘
                   ↓
               Adjudicator
                   ↓
             Action Plan

This is particularly good for analysis.

It is less useful as the sole abstraction for execution.

MarinaAI should therefore have both:

Capability agents

and:

Review agents

Do not conflate them.

16. Memory architecture

This is an area where Leon is ahead conceptually.

Leon explicitly separates:

durable preferences

day-to-day context

conversational context

and also maintains environmental context and a compact self-model. 
GitHub

This is superior to simply storing every conversation.

A good Marina architecture should become:

┌───────────────────────────────┐
│ Identity / Preferences        │
│ "User prefers concise answers"│
└───────────────┬───────────────┘
                │
┌───────────────▼───────────────┐
│ Episodic Memory               │
│ "Yesterday we discussed X"    │
└───────────────┬───────────────┘
                │
┌───────────────▼───────────────┐
│ Working Context               │
│ Current application/document  │
└───────────────┬───────────────┘
                │
┌───────────────▼───────────────┐
│ Turn Context                  │
│ Current conversation          │
└───────────────────────────────┘

And importantly:

not all memory should be retrieved for every prompt.

17. CODEC memory lesson

CODEC uses SQLite/FTS5-based searchable memory and exposes that memory through MCP. The repository describes FTS5 memory search, BM25 retrieval and persistent conversation history. 
GitHub

That's a useful pragmatic lesson:

Don't over-engineer vector memory prematurely.

For a desktop assistant, SQLite + FTS5 + metadata + recency + semantic embeddings later is a very reasonable progression.

18. MCP: the biggest CODEC lesson

This is arguably CODEC's most strategically important architecture.

CODEC is simultaneously:

MCP Client
     +
MCP Server

It can consume external tools while exposing its own workstation capabilities to external agents. The repository explicitly describes Claude, Cursor, VS Code and even CODEC-to-CODEC interaction through MCP. 
GitHub

This changes the architecture from:

AI → CODEC

to:

              ┌─────────────┐
              │   Marina    │
              └──────┬──────┘
                     │
                  MCP Server
                     │
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
   Claude          Cursor         IDE
       │
       └──── MCP Client ────→ external tools
Marina should implement this.

But with strict policy.

19. MCP security architecture Marina should use

Never expose:

terminal
shell
process control
filesystem
mouse
clipboard

as unrestricted MCP primitives.

Instead:

MCP
 ↓
Capability Registry
 ↓
Policy Engine
 ↓
Consent
 ↓
Sandbox
 ↓
Action
 ↓
Audit

Every capability should declare:

YAML
risk: low | medium | high | critical
requires_consent: true
network_access: false
filesystem_scope: restricted
destructive: false

This is much more scalable than maintaining a giant blocklist.

CODEC already demonstrates the importance of explicit MCP allowlisting and hard blocks for dangerous tools. 
GitHub

20. Comprehensive comparison matrix
Dimension	Leon	CODEC	MarinaAI
Primary philosophy	Modular assistant platform	AI workstation	Ambient desktop companion
Primary target	Developers/power users	macOS power users	Linux/GNOME power users
OS	Linux/macOS/Windows	macOS-first	Linux/GNOME
UI	Web UI + assistant interface	Dashboard + overlays + system-wide UI	Zero-UI + GNOME indicator
Voice	Capability among broader assistant stack	Major interaction modality	Core interaction primitive
STT	Pluggable/local-capable	Whisper/local	Local Faster-Whisper/whisper.cpp
TTS	Pluggable	Kokoro	Piper/local
Streaming	General streaming	Strong	Architectural priority
TTFA	Not central	Good	Primary optimization target
Barge-in	Supported conceptually	Voice interruption	Explicit cancellation primitive
Dictation	General capability	Excellent	Good but less central
Computer control	Skills/tools	Vision + mouse + native automation	Native Linux integration; vision opportunity
Vision UI control	Not central	Major differentiator	Should be fallback
MCP	Tool-oriented architecture	Client + Server	Major opportunity
Agent model	Controlled + agentic	Autonomous crews	Specialist analysis/review
Memory	Layered	SQLite/FTS5 persistent	Needs stronger layered model
Persistence	Context + memory	SQLite/files/audit	Lightweight conversational state
Privacy	Local + remote	Local-first	Local-first STT
Extensibility	Excellent	Excellent	Currently narrower
Real-time suitability	Moderate	Moderate	Potentially excellent
Fault isolation	Runtime/bridge separation	Strong process isolation	Should use selective isolation
OS integration	Cross-platform abstraction	Deep macOS integration	Deep Linux integration
Best architectural trait	Capability model	OS control plane	Interaction latency
Biggest weakness	Less differentiated UX	Complexity/scope	Ecosystem breadth/maturity
Strategic moat	Skills ecosystem	Workstation control	Ambient low-latency UX
21. What MarinaAI should borrow from Leon
Priority 1 — Skill contract

This should be the first major architectural adoption.

Something conceptually like:

Skill
 ├── metadata
 ├── triggers
 ├── permissions
 ├── context requirements
 ├── actions
 └── implementation

Then:

Skill
 ↓
Action
 ↓
Tool
 ↓
Function
 ↓
OS primitive

This gives MarinaAI a stable capability ABI.

Priority 2 — execution modes

Borrow Leon's three-mode concept almost directly:

Ambient mode

Fast deterministic interaction.

"mute microphone"
→ native action
Controlled mode

Explicit known workflow.

"open project"
→ deterministic skill
Agent mode

Open-ended planning.

"investigate why this service is failing"
→ agent

This is an excellent way to prevent unnecessary LLM calls.

22. Priority 3 — layered memory

Adopt:

L0 — current utterance
L1 — current session
L2 — current day/context
L3 — durable user preferences
L4 — indexed episodic memory

Retrieval should be budgeted.

For example:

simple command → L0 only


conversation → L0 + L1


contextual task → L0 + L1 + L2


personal preference question → L0 + L3


historical question → L0 + retrieval L4

That dramatically reduces prompt bloat.

23. Priority 4 — proactive pulse

This should be borrowed cautiously.

The concept is good:

periodic bounded evaluation
          ↓
"Is anything worth telling the user?"

But Marina's philosophy is ambient minimalism.

Therefore the rule should be:

Proactivity must have a higher confidence threshold than reactivity.

Bad ambient assistant:

"You have three emails."

Good ambient assistant:

"Your build failed twice in the last five minutes."

The second is actionable.

24. What MarinaAI should borrow from CODEC
1. Bidirectional MCP — absolutely

This should be a major Marina milestone.

Marina becomes:

the Linux desktop MCP server.

Then Claude/Cursor/VS Code can say:

marina.clipboard.read
marina.window.active
marina.screen.capture
marina.notification.send
marina.audio.output
marina.desktop.open
marina.file.select

This makes MarinaAI useful even when Marina itself isn't the "brain."

That is a critical strategic distinction:

Marina should become infrastructure for other agents.

25. 2. Vision computer use

Yes—but do not make it the primary interaction mechanism.

Implement:

semantic API
     ↓
accessibility API
     ↓
browser automation
     ↓
vision
     ↓
human confirmation

Vision becomes the universal escape hatch.

For example:

"Click the blue Continue button"

If AT-SPI can't expose it:

screenshot → local UI model → coordinate → click

This gives Marina CODEC-like universality without sacrificing Linux-native semantics.

26. 3. F5-style live dictation

This is one of CODEC's best UX ideas.

CODEC explicitly supports hands-free live typing where words stream into the current cursor location. 
GitHub

Marina should implement the Linux equivalent:

hotkey
 ↓
microphone
 ↓
streaming STT
 ↓
partial transcript
 ↓
Wayland-compatible text injection
 ↓
current application

The key distinction is:

Normal voice assistant
speak → wait → answer
Live dictation
speak → text appears continuously

The second is much more valuable for developers and knowledge workers.

27. 4. Auditability

Borrow CODEC's audit philosophy.

Every privileged action should generate:

timestamp
session_id
actor
intent
tool
arguments_hash
permission
consent
result
duration
error

This becomes essential once Marina starts controlling the desktop.

28. Marina's ideal future architecture

I would converge toward this:

                         ┌───────────────────────┐
                         │     GNOME Shell       │
                         │  top bar / indicator   │
                         └───────────┬───────────┘
                                     │
                              D-Bus / Portal
                                     │
                    ┌────────────────▼────────────────┐
                    │       MARINA CONTROL PLANE     │
                    │            Rust                 │
                    └────────────────┬────────────────┘
                                     │
              ┌──────────────────────┼─────────────────────┐
              │                      │                     │
              ▼                      ▼                     ▼
       REAL-TIME PLANE         CAPABILITY PLANE       AGENT PLANE
              │                      │                     │
        PipeWire/SPSC          Skill Registry          Planner
              │                      │                     │
        ┌─────┴─────┐          ┌─────┴──────┐        ┌────┴─────┐
        │           │          │            │        │          │
       STT         TTS       Native       Vision   Specialist  Reviewer
        │                      tools        │        agents     agents
        │                      │            │
        └──────────────┬───────┴────────────┘
                       │
                 POLICY ENGINE
                       │
                ┌──────┴──────┐
                │             │
              MCP           Audit
             Server
                │
       ┌────────┼───────────┐
       │        │           │
    Claude    Cursor      VS Code

This is the architecture I would target.

29. Most important architectural boundary

Do not let the LLM directly own the real-time subsystem.

Bad:

LLM
 ↓
Python
 ↓
audio

Better:

LLM
 ↓
intent/event
 ↓
control plane
 ↓
real-time subsystem

And even better:

                    LLM
                     │
               asynchronous
                     │
              ┌──────▼──────┐
              │ Control API │
              └──────┬──────┘
                     │
             bounded commands
                     │
              ┌──────▼──────┐
              │ Rust RT Core│
              └──────┬──────┘
                     │
                  PipeWire

The LLM can request:

START_CAPTURE
STOP_CAPTURE
CANCEL_RESPONSE
PLAY_AUDIO
INJECT_TEXT

but it should never manipulate the audio ring buffer directly.

30. Architectural traps MarinaAI should avoid
Trap 1 — becoming "CODEC for Linux"

This is the biggest strategic danger.

CODEC already owns:

workstation control

autonomous agents

vision

MCP

dictation

dashboard

integrations

remote access

many skills

Trying to replicate all of that immediately would dilute Marina's strongest differentiator.

Don't compete on feature count.

Compete on:

latency + Linux integration + ambient ergonomics.

Trap 2 — daemon explosion

CODEC's process swarm is useful, but copying it wholesale would create:

daemon A
daemon B
daemon C
daemon D
daemon E
...

and eventually:

"Why isn't Marina responding?"

followed by:

systemctl status marina-*

For an assistant, that is unacceptable UX.

Use process isolation only where failure isolation or security requires it.

31. Trap 3 — putting Python in the RT path

Python is excellent for:

LLM clients

orchestration

model APIs

agent logic

integrations

Python is not where I would build:

audio callbacks

real-time buffers

scheduling-critical playback

hard cancellation paths

The Rust boundary should be extremely small and boring.

32. Trap 4 — premature multi-agent complexity

Multi-agent systems are seductive.

But:

one request
 ↓
planner
 ↓
agent A
 ↓
agent B
 ↓
reviewer
 ↓
critic
 ↓
synthesizer

can transform a 500 ms task into a 30-second task.

For an ambient assistant this is disastrous.

Marina should establish:

Latency classes
Class	Target
Hotkey/cancel	<50 ms perceived
UI state change	<100 ms
Local deterministic command	<200 ms
First audio	<500 ms ideal
Normal LLM response	1–3 s
Agent workflow	seconds/minutes

Never allow an agentic workflow to accidentally enter the interactive latency class.

33. Trap 5 — excessive context

Ambient assistants have a unique problem:

context is expensive because latency matters.

Don't send:

entire clipboard
+
entire conversation
+
all memory
+
screen
+
application state

to every model.

Instead build a context compiler:

user intent
      ↓
context requirements
      ↓
minimal context selection
      ↓
prompt

For example:

"Explain this error"

requires:

active clipboard
+ recent conversation

not:

entire memory database
34. Trap 6 — uncontrolled MCP exposure

MCP can turn Marina into an extremely powerful attack surface.

A malicious external agent should never be able to simply request:

execute_shell(...)

because "MCP integration" was enabled.

Use capability tiers:

Tier 0

Read-only:

current window

clipboard

system state

Tier 1

Non-destructive:

notifications

text insertion

opening applications

Tier 2

Potentially consequential:

file modifications

network operations

sending messages

Tier 3

Dangerous:

shell

process termination

credential access

destructive filesystem operations

Require explicit approval for Tier 2/3.

35. Trap 7 — vision-first computer use

Vision is powerful but probabilistic.

A model can interpret:

"Delete this"

and click the wrong button.

Therefore:

semantic APIs first, vision last.

This is one place where Leon's deterministic skills architecture should directly influence Marina.

36. Trap 8 — treating "local-first" as "everything local"

Marina's current architecture makes a very sensible distinction: STT can be local by default while the intelligence layer can select among Groq, OpenRouter, OpenAI, Ollama, LM Studio and other providers. 
GitHub
+1

That is the correct model.

Privacy should be data-class based, not ideological.

For example:

Microphone audio       → local only
Clipboard              → local by default
Credentials            → local only
Normal text            → configurable
Anonymous research     → cloud allowed

This is more practical than forcing every workload onto a local model.

37. Strategic ranking

If I were allocating engineering effort to MarinaAI:

Initiative	Priority	Reason
Rust real-time audio core	P0	Core differentiation
Cancellation/barging architecture	P0	Required for natural voice
Skill/capability registry	P0	Scalability
Layered memory	P0	Personal assistant maturity
Linux semantic desktop APIs	P0	OS differentiation
Bidirectional MCP	P1	Ecosystem leverage
Live dictation	P1	Major productivity UX
Vision fallback	P1	Universal computer use
Audit/policy engine	P1	Security prerequisite
Proactive pulse	P2	Useful after core reliability
Large agent ecosystem	P3	Don't chase feature count
Huge GUI/dashboard	P3	Conflicts with zero-UI thesis
38. The strongest combined architecture

The three projects collectively suggest a very strong synthesis:

From Leon

Capability architecture

Skills → Actions → Tools → Functions
From CODEC

OS control + MCP

AI ↔ Desktop
From Marina

Real-time interaction

Human ↔ Voice ↔ Desktop

Combine them:

                   ┌───────────────┐
                   │      LLM      │
                   └───────┬───────┘
                           │
                     Agent Runtime
                           │
                    Skill Registry
                           │
                 ┌─────────┴─────────┐
                 │                   │
          Deterministic         Agentic
            Actions              Plans
                 │                   │
                 └─────────┬─────────┘
                           │
                    Policy Engine
                           │
            ┌──────────────┼──────────────┐
            │              │              │
          Native         MCP          Vision
          Linux          Server        Fallback
            │              │              │
            └──────────────┼──────────────┘
                           │
                    Desktop Control
                           │
                     Rust RT Core
                           │
                       PipeWire
                           │
                     Voice Interface

That is a significantly stronger architecture than simply combining features from the three repositories.

39. Final assessment
Leon wins at:

assistant architecture

Its biggest lesson is that an assistant should have a formal capability model, deterministic execution path, agentic execution path and layered memory rather than treating every request as an LLM prompt. 
GitHub

CODEC wins at:

computer control

Its biggest lesson is that the assistant should become an OS-level tool provider, not merely a chat application. Its bidirectional MCP architecture is particularly powerful. 
GitHub

MarinaAI wins at:

interaction architecture

Its most interesting contribution is making voice interaction a real-time desktop primitive, with local-first STT, streaming sentence-to-TTS behavior, explicit barge-in and native GNOME/Wayland integration. 
GitHub
+1

The strategic recommendation for MarinaAI

I would not try to turn MarinaAI into a Linux clone of CODEC.

I would turn it into:

the low-latency Linux AI interaction substrate that any agent can use.

That means its north-star architecture should be:

Rust real-time core + PipeWire + GNOME/D-Bus/Portals + Leon-style capability registry + CODEC-style bidirectional MCP + layered memory + optional vision computer use.

The killer experience becomes:

Press one key → speak → first audio begins almost immediately → interrupt naturally → the assistant understands the current application/context → execute a deterministic Linux action when possible → escalate to an agent only when necessary → allow external agents such as Claude/Cursor/VS Code to control Marina through MCP.

That is a much sharper architectural identity than "another open-source AI assistant."

One final caveat is worth preserving in the design documentation: the current MarinaAI public repository verifies the voice/GNOME/multi-provider architecture, but I would treat the Rust/PipeWire/SPSC/EvidenceGraph material in the supplied brief as a target architecture until those components can be verified in the repository itself. The repository currently exposes explicit architecture/overhaul documents alongside its Python implementation, which makes that distinction particularly important for an engineering roadmap. 
GitHub

Leon source repository
 · CODEC source repository
 · MarinaAI source repository