Yes. I would rebuild MarinaAI as a Rust real-time systems daemon with a deliberately isolated audio plane, rather than as a conventional async application with audio callbacks mixed into Tokio.

The key architectural correction is this:

Tokio/D-Bus/networking/LLM orchestration must never execute on the real-time audio thread.
The audio thread does bounded, allocation-free sample movement only. Everything expensive crosses a bounded queue.

For Linux specifically, I would make PipeWire the primary audio backend, with pipewire-rs/libspa rather than putting rodio at the center. pipewire-rs exposes the native PipeWire model of main loops, contexts, cores, registries and streams, while cpal is a useful portability/fallback abstraction whose callbacks are already designed to run on a high-priority audio thread. 
PipeWire
+1

1. Target architecture
                         ┌─────────────────────────────────────┐
                         │          GNOME Shell                 │
                         │                                     │
                         │  Top-bar indicator                  │
                         │  Listening visualizer               │
                         │  Model selector                     │
                         │  Quick settings                     │
                         └──────────────┬──────────────────────┘
                                        │ Session D-Bus
                                        ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                         MarinaAI Core Daemon                               │
│                                                                           │
│  org.marina.Assistant                                                     │
│                                                                           │
│ ┌──────────────────┐       bounded       ┌─────────────────────────────┐ │
│ │ D-Bus Controller │ ──────────────────► │ Session / State Machine     │ │
│ └──────────────────┘                     └──────────────┬──────────────┘ │
│                                                         │                 │
│              ┌──────────────────────────────────────────┼────────────┐    │
│              │                                          │            │    │
│              ▼                                          ▼            ▼    │
│ ┌────────────────────────┐                  ┌────────────────┐ ┌────────┐│
│ │ Global Shortcut        │                  │ STT Supervisor │ │ TTS    ││
│ │ XDG Portal             │                  │                │ │ Engine ││
│ └───────────┬────────────┘                  └───────┬────────┘ └───┬────┘│
│             │                                       │              │     │
│             │                                       ▼              │     │
│             │                              ┌─────────────────┐     │     │
│             │                              │ whisper.cpp     │     │     │
│             │                              │ / whisper-rs    │     │     │
│             │                              └────────┬────────┘     │     │
│             │                                       │ transcript   │     │
│             │                                       ▼              │     │
│             │                              ┌─────────────────┐     │     │
│             │                              │ Sentence        │     │     │
│             │                              │ Stream Parser   │     │     │
│             │                              └────────┬────────┘     │     │
│             │                                       │ chunks       │     │
│             │                                       ▼              │     │
│             │                              ┌─────────────────┐     │     │
│             │                              │ chatgpt-cli     │─────┘     │
│             │                              │ UDS IPC         │           │
│             │                              └────────┬────────┘           │
│             │                                       │ token stream       │
│             │                                       ▼                    │
│             │                              ┌─────────────────┐            │
│             │                              │ Sentence        │            │
│             │                              │ Scheduler       │            │
│             │                              └────────┬────────┘            │
│             │                                       │                    │
│             ▼                                       ▼                    │
│ ┌──────────────────────────────────────────────────────────────────────┐ │
│ │                         Audio Plane                                  │ │
│ │                                                                      │ │
│ │ PipeWire Capture ─► SPSC ─► VAD/STT ─────────────────────────────┐  │ │
│ │                                                                  │  │ │
│ │ PipeWire Playback ◄─ SPSC ◄─ Mixer ◄─ TTS PCM ◄─ Piper           │  │ │
│ │                                                                  │  │ │
│ │        ^                                                         │  │ │
│ │        └────────────── BARGE-IN / CANCEL ────────────────────────┘  │ │
│ └──────────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
                           ┌─────────────────────────┐
                           │ Unix Domain Socket      │
                           │ /run/user/.../chatgpt   │
                           └────────────┬────────────┘
                                        │
                                        ▼
                           ┌─────────────────────────┐
                           │ chatgpt-cli              │
                           │                         │
                           │ Provider router         │
                           │ Groq                    │
                           │ OpenRouter              │
                           │ ChatGPT browser fallback│
                           │ Multi-agent synthesis   │
                           └─────────────────────────┘

There should be four distinct latency domains:

RT audio domain — microseconds/milliseconds.

Speech domain — VAD + Whisper.

Reasoning domain — LLM/network.

Desktop-control domain — D-Bus/GNOME/portal.

Never allow a slow domain to back-pressure a faster domain indefinitely.

2. Recommended Rust architecture

I would choose:

Rust
├── pipewire
├── libspa
├── tokio
├── zbus
├── tokio-util
├── ringbuf / custom SPSC
├── whisper.cpp FFI or whisper-rs
├── serde
├── tracing
├── nix
└── smallvec

zbus is a particularly good fit here: current versions provide async D-Bus support and an #[interface] macro that generates interface/introspection machinery. 
Docs.rs
+1

For audio, pipewire-rs is the preferred Linux implementation because MarinaAI is explicitly Linux/GNOME/PipeWire-oriented. cpal can remain behind an AudioBackend trait if portability matters. 
PipeWire
+1

I would not use rodio as the architectural center. It is convenient application-level audio playback, but MarinaAI needs explicit queue ownership, cancellation, buffering, clocks and PipeWire stream control.

3. Thread model

This is more important than the choice between Rust and C++.

CPU
│
├── RT Thread 0: PipeWire capture callback
│      │
│      └── write samples → Capture SPSC
│
├── RT Thread 1: PipeWire playback callback
│      │
│      └── read samples ← Playback SPSC
│
├── Audio Worker
│      ├── resampling
│      ├── VAD
│      ├── level calculation
│      └── frame aggregation
│
├── STT Worker
│      ├── Whisper context
│      ├── incremental decoding
│      └── transcript events
│
├── Orchestrator
│      ├── sentence parser
│      ├── chatgpt-cli UDS
│      ├── response scheduler
│      └── cancellation
│
├── TTS Worker
│      ├── Piper
│      ├── PCM decoding
│      └── Playback SPSC
│
└── Tokio/D-Bus Thread(s)
       ├── GNOME
       ├── XDG Portal
       └── configuration
RT callback rules

Inside a PipeWire/CPAL callback:

Allowed

atomic loads/stores

ring-buffer push/pop

pointer arithmetic

sample conversion

simple gain

bounded counters

Forbidden

heap allocation

String

Vec::push

mutex acquisition

D-Bus

logging

filesystem I/O

network I/O

Whisper

Tokio

Piper

blocking system calls

The callback should effectively look like:

Rust
fn audio_input_callback(input: &[f32], capture: &SpscProducer<f32>) {
    capture.push_slice(input);
}

and playback:

Rust
fn audio_output_callback(output: &mut [f32], playback: &SpscConsumer<f32>) {
    playback.pop_slice_or_silence(output);
}

If the consumer can't provide enough samples, output silence, increment an underrun counter, and continue. Never block.

4. SPSC buffering

Use separate queues:

Capture:
PipeWire → [SPSC: ~100–300 ms] → Audio worker


STT:
Audio worker → [bounded frame queue] → Whisper


TTS:
Piper → [SPSC: ~100–500 ms] → PipeWire


Events:
workers → [bounded async channel] → Orchestrator

Do not make the audio queue unbounded.

A useful starting configuration:

Sample rate:       48 kHz
Channels:          1 capture / 2 playback
PW quantum:        128–256 frames
Capture ring:      16384–32768 samples
Playback ring:     32768–65536 samples
STT frame:         20–30 ms
VAD analysis:      10–20 ms

At 48 kHz, 16,384 mono samples is ~341 ms of capacity.

That's a buffer capacity, not a desired latency. The normal occupancy should remain very low.

5. Audio state machine

Don't allow independent threads to invent state.

Use one authoritative state machine:

IDLE
 │
 │ shortcut
 ▼
ARMING
 │
 ▼
LISTENING
 │
 │ VAD speech
 ▼
CAPTURING
 │
 │ endpoint detected
 ▼
TRANSCRIBING
 │
 ▼
THINKING
 │
 │ first response sentence
 ▼
SYNTHESIZING
 │
 ▼
SPEAKING
 │
 │ completed
 └──────────────► IDLE




ANY STATE
   │
   │ shortcut / Cancel / barge-in
   ▼
CANCELLING
   │
   ├── stop generation
   ├── invalidate TTS generation
   ├── flush playback ring
   ├── reset sentence parser
   └── reset audio state
   │
   ▼
IDLE

Use a monotonically increasing generation ID as well as an atomic cancellation flag:

Rust
struct Generation {
    id: AtomicU64,
    cancelled: AtomicBool,
}

This is safer than cancellation alone.

Imagine:

Generation 41
    Piper output A
    ↓


user barges in


Generation 42
    ↓


old Piper packet arrives late

The playback worker rejects packet 41 because its generation doesn't equal the active generation 42.

That makes cancellation deterministic even when an external subprocess or provider cannot stop instantly.

6. Deterministic barge-in

Use three mechanisms simultaneously:

AtomicBool cancelled
        +
AtomicU64 generation
        +
bounded playback queue flush

Conceptually:

Rust
fn cancel_generation(state: &State) {
    state.cancelled.store(true, Ordering::Release);


    let next = state.generation.fetch_add(1, Ordering::AcqRel) + 1;


    state.playback_queue.clear();


    state.tts_cancel.notify_waiters();
    state.llm_cancel.notify_waiters();


    state.cancelled.store(false, Ordering::Release);


    tracing::debug!(generation = next, "generation cancelled");
}

For an actual implementation I would make the generation transition a single serialized operation in the orchestrator, while the RT side only observes atomics.

Never hold a mutex while cancelling another subsystem.

That is how audio applications end up with deadlocks such as:

D-Bus thread
  locks State
    waits TTS


TTS thread
  locks TTS
    waits State


Audio thread
  waits State

The RT thread should have zero mutex dependencies.

7. Local STT architecture

Your local-first requirement is exactly right.

I would make the STT abstraction:

Rust
#[async_trait]
trait SpeechRecognizer {
    async fn transcribe_stream(
        &self,
        frames: AudioFrameStream,
        cancel: CancellationToken,
    ) -> Result<TranscriptStream>;
}

Implementations:

LocalWhisper
    └── whisper.cpp / whisper-rs


CloudWhisper
    └── explicit opt-in
        └── Groq


MockRecognizer
    └── testing

whisper.cpp is particularly attractive because the project supports CPU SIMD, integer quantization, Vulkan, NVIDIA acceleration, CPU-only execution and VAD, and its current ggml CPU feature detection includes AVX/AVX2/AVX512 variants. 
GitHub
+1

It also has explicit CUDA and Vulkan backends. 
GitHub
+1

Model policy

I would not hard-code one model.

TOML
[stt]
backend = "local"
model = "base.en"
quantization = "q5_1"


[stt.fallback]
enabled = false
provider = "groq"

Recommended tiers:

tiny.en
    lowest latency
    weaker recognition


base.en
    default desktop choice


small.en
    higher quality
    higher latency


large-v3-turbo / equivalent
    high-quality machines
    optional

And dynamically select:

CPU only
   ↓
tiny/base quantized


AVX512 + strong CPU
   ↓
base/small quantized


NVIDIA GPU
   ↓
CUDA accelerated model


AMD/Intel GPU
   ↓
Vulkan where benchmark proves benefit

Do not assume "GPU = faster". Measure end-to-end decode latency on each target.

8. The critical TTFA issue

Your sub-200 ms TTFA requirement needs one important qualification.

A pipeline of:

complete utterance
 → Whisper
 → complete LLM response
 → Piper
 → playback

will generally not reliably hit <200 ms.

The architecture should instead target:

voice onset
   ↓
20 ms audio frames
   ↓
VAD
   ↓
incremental Whisper
   ↓
partial transcript
   ↓
LLM streaming
   ↓
sentence boundary
   ↓
Piper
   ↓
first PCM
   ↓
PipeWire

The actual optimization target should be:

TTFA =
capture
+ VAD/STT partial
+ first LLM tokens
+ sentence detection
+ Piper startup
+ first PCM
+ PipeWire scheduling
Target budget

An aggressive target could be:

Audio capture/VAD             10–25 ms
Incremental STT               40–80 ms
LLM first tokens               30–60 ms
Sentence boundary              5 ms
Piper first audio             20–50 ms
PipeWire scheduling            5–15 ms
---------------------------------------
Target                         ~110–235 ms

So <200 ms should be a p95 engineering target on selected hardware, not an architectural guarantee.

The biggest trick is to never wait for the entire LLM answer.

9. Streaming response pipeline

Instead of:

LLM → entire String → regex → Piper

use:

LLM token
   ↓
micro-token buffer
   ↓
sentence boundary detector
   ↓
SentenceReady
   ↓
Piper
   ↓
PCM
   ↓
playback queue

For example:

LLM:


"The answer is probably X. However, there is
one important caveat: Y. I would therefore
recommend Z."


           ↓


Sentence 1
"The answer is probably X."


           ↓ immediately


Piper(sentence 1)


           ↓


Sentence 2
"However, there is one important caveat: Y."


           ↓


Piper(sentence 2)

While sentence 1 is playing, sentence 2 can be synthesized.

10. Streaming sentence tokenizer

Do not use regex.

You need a state machine.

Important states:

Rust
struct SentenceParser {
    buffer: String,


    in_code_fence: bool,
    in_inline_code: bool,


    paren_depth: u32,
    bracket_depth: u32,


    last_char: Option<char>,
}

Then classify punctuation contextually.

The important rule is:

A period is not a sentence boundary merely because the preceding character is a letter.

For example:

Dr. Smith arrived.
e.g. this works.
Version 3.14 is stable.
The value is 10.5.
Mr. Jones agreed.
Practical tokenizer
Rust
#[derive(Debug, Clone)]
pub struct Sentence {
    pub text: String,
}


pub struct SentenceParser {
    buf: String,
    in_fence: bool,
    in_inline_code: bool,
}


impl SentenceParser {
    pub fn new() -> Self {
        Self {
            buf: String::new(),
            in_fence: false,
            in_inline_code: false,
        }
    }


    pub fn push(&mut self, token: &str) -> Vec<Sentence> {
        self.buf.push_str(token);


        let mut result = Vec::new();


        loop {
            let Some(idx) = self.find_boundary() else {
                break;
            };


            let end = idx + 1;
            let sentence = self.buf[..end].trim().to_string();


            if !sentence.is_empty() {
                result.push(Sentence { text: sentence });
            }


            self.buf.drain(..end);
        }


        result
    }


    pub fn finish(&mut self) -> Option<Sentence> {
        let text = self.buf.trim();


        if text.is_empty() {
            None
        } else {
            let result = Sentence {
                text: text.to_string(),
            };


            self.buf.clear();
            Some(result)
        }
    }


    fn find_boundary(&mut self) -> Option<usize> {
        let chars: Vec<char> = self.buf.chars().collect();


        let mut i = 0;


        while i < chars.len() {
            if i + 2 < chars.len()
                && chars[i] == '`'
                && chars[i + 1] == '`'
                && chars[i + 2] == '`'
            {
                self.in_fence = !self.in_fence;
                i += 3;
                continue;
            }


            if self.in_fence {
                i += 1;
                continue;
            }


            if chars[i] == '`' {
                self.in_inline_code = !self.in_inline_code;
                i += 1;
                continue;
            }


            if self.in_inline_code {
                i += 1;
                continue;
            }


            match chars[i] {
                '!' | '?' => {
                    if self.followed_by_space_or_end(&chars, i) {
                        return Some(i);
                    }
                }


                '.' => {
                    if self.is_period_boundary(&chars, i) {
                        return Some(i);
                    }
                }


                _ => {}
            }


            i += 1;
        }


        None
    }


    fn followed_by_space_or_end(&self, chars: &[char], i: usize) -> bool {
        match chars.get(i + 1) {
            None => true,
            Some(c) => c.is_whitespace(),
        }
    }


    fn is_period_boundary(&self, chars: &[char], i: usize) -> bool {
        if i + 1 < chars.len() && chars[i + 1].is_ascii_digit() {
            return false;
        }


        if i > 0 && chars[i - 1].is_ascii_digit() {
            if i + 1 < chars.len() && chars[i + 1].is_ascii_digit() {
                return false;
            }
        }


        let word = preceding_word(chars, i);


        const ABBREVIATIONS: &[&str] = &[
            "Mr", "Mrs", "Ms", "Dr", "Prof", "Sr", "Jr",
            "St", "vs", "etc", "e.g", "i.e",
        ];


        if ABBREVIATIONS.contains(&word.as_str()) {
            return false;
        }


        self.followed_by_space_or_end(chars, i)
    }
}


fn preceding_word(chars: &[char], end: usize) -> String {
    let mut start = end;


    while start > 0 {
        let c = chars[start - 1];


        if c.is_alphanumeric() || c == '.' {
            start -= 1;
        } else {
            break;
        }
    }


    chars[start..end].iter().collect()
}

For production I would improve this further by avoiding the temporary Vec<char> and implementing a byte-indexed UTF-8-safe scanner, but the important architectural property is the state machine, not regex.

Markdown-specific policy

For TTS, you should actually have another stage:

LLM Markdown
      ↓
Markdown-aware sentence parser
      ↓
TTS normalization
      ↓
Piper

TTS should not literally read:

```rust
fn main() {}


Instead:


```text
"The following code example..."

or, if code needs to be spoken:

"Code block omitted."

That policy belongs in TtsTextNormalizer.

11. Piper integration

Don't make Piper part of the RT process.

Use:

TTS scheduler
    │
    ├── sentence 1
    ├── sentence 2
    └── sentence 3
          │
          ▼
       Piper
          │
          ▼
      PCM chunks
          │
          ▼
    bounded playback queue

Each PCM packet carries:

Rust
struct AudioPacket {
    generation: u64,
    sequence: u64,
    samples: Arc<[f32]>,
}

The playback worker checks:

Rust
if packet.generation != current_generation {
    return; // stale audio
}

This makes a race between Piper and barge-in harmless.

12. D-Bus API

Use the session bus:

Bus:
org.marina.Assistant


Object:
/org/marina/Assistant


Interface:
org.marina.Assistant
Proposed interface
XML
<node>
  <interface name="org.marina.Assistant">


    <method name="StartRecording">
    </method>


    <method name="StopRecording">
    </method>


    <method name="Cancel">
    </method>


    <method name="InjectClipboard">
      <arg name="text" type="s" direction="in"/>
    </method>


    <method name="SetModel">
      <arg name="model" type="s" direction="in"/>
    </method>


    <method name="GetState">
      <arg name="state" type="s" direction="out"/>
    </method>


    <signal name="StateChanged">
      <arg name="state" type="s"/>
    </signal>


    <signal name="TranscriptReady">
      <arg name="text" type="s"/>
    </signal>


    <signal name="AudioLevel">
      <arg name="level" type="d"/>
    </signal>


    <signal name="Error">
      <arg name="message" type="s"/>
    </signal>


  </interface>
</node>

I'd also add:

GenerationChanged(t)
ModelChanged(s)
ListeningChanged(b)

eventually, although they aren't essential to v1.

13. Rust D-Bus implementation

With current zbus, the interface can be expressed approximately as:

Rust
use zbus::{interface, SignalEmitter};


pub struct AssistantDbus {
    controller: ControllerHandle,
}


#[interface(name = "org.marina.Assistant")]
impl AssistantDbus {
    async fn start_recording(&self) -> zbus::fdo::Result<()> {
        self.controller.start_recording().await
            .map_err(|e| zbus::fdo::Error::Failed(e.to_string()))
    }


    async fn stop_recording(&self) -> zbus::fdo::Result<()> {
        self.controller.stop_recording().await
            .map_err(|e| zbus::fdo::Error::Failed(e.to_string()))
    }


    async fn cancel(&self) -> zbus::fdo::Result<()> {
        self.controller.cancel().await
            .map_err(|e| zbus::fdo::Error::Failed(e.to_string()))
    }


    async fn inject_clipboard(
        &self,
        text: &str,
    ) -> zbus::fdo::Result<()> {
        self.controller.inject_clipboard(text.to_owned()).await
            .map_err(|e| zbus::fdo::Error::Failed(e.to_string()))
    }


    async fn get_state(&self) -> String {
        self.controller.state().await
    }


    #[zbus(signal)]
    async fn state_changed(
        signal_emitter: &SignalEmitter<'_>,
        state: &str,
    ) -> zbus::Result<()>;


    #[zbus(signal)]
    async fn transcript_ready(
        signal_emitter: &SignalEmitter<'_>,
        text: &str,
    ) -> zbus::Result<()>;


    #[zbus(signal)]
    async fn audio_level(
        signal_emitter: &SignalEmitter<'_>,
        level: f64,
    ) -> zbus::Result<()>;
}

The zbus interface macro supports methods and signals and generates D-Bus introspection support. 
Docs.rs

14. D-Bus should not carry audio

This is important.

Don't do:

D-Bus → audio samples

D-Bus is for control/events:

StartRecording
StopRecording
StateChanged
TranscriptReady
AudioLevel

Audio remains entirely inside the audio plane.

Even AudioLevel should be throttled:

audio callback:
    atomic level


UI publisher:
    20–30 Hz

not one D-Bus signal per audio callback.

15. GNOME Shell extension

GNOME extensions currently require metadata.json and extension.js; modern GJS extensions use the Extension, PanelMenu, St and related APIs. 
GJS Guide
+1

Structure:

marina@yourdomain/
├── extension.js
├── metadata.json
├── stylesheet.css
└── schemas/
    └── org.gnome.shell.extensions.marina.gschema.xml
metadata.json
JSON
{
  "uuid": "marina@yourdomain",
  "name": "MarinaAI",
  "description": "MarinaAI desktop assistant integration",
  "shell-version": [
    "45",
    "46",
    "47",
    "48",
    "49",
    "50"
  ]
}

In the actual release, pin this list to the GNOME versions you CI-test rather than claiming compatibility blindly.

16. GNOME extension interaction
GNOME Shell
     │
     │ Gio.DBusProxy
     ▼
org.marina.Assistant
     │
     ├── StartRecording()
     ├── StopRecording()
     ├── Cancel()
     ├── InjectClipboard()
     │
     └── signals
           ├── StateChanged
           ├── TranscriptReady
           └── AudioLevel

Extension UI:

┌─────────────────────────┐
│ 🎙 Marina   ● Listening │
├─────────────────────────┤
│ Model                   │
│   ● local/base.en       │
│   ○ local/tiny.en       │
│   ○ cloud/Groq          │
├─────────────────────────┤
│ ●●●●●●●░░░░  audio      │
├─────────────────────────┤
│ [ Cancel ]              │
└─────────────────────────┘

The visualizer should consume a smoothed scalar:

AudioLevel ∈ [0, 1]

rather than raw audio.

17. Wayland global shortcuts

This part of your design is correct conceptually, but I would change one word:

Portal-based global shortcuts are the correct Wayland architecture, but don't describe them as an unconditional guarantee.

The XDG Global Shortcuts portal is explicitly designed to register shortcuts that activate independently of the focused application, with session-based bindings and Activated/Deactivated signals. 
Flatpak

So the stack should be:

MarinaAI
   │
   ▼
org.freedesktop.portal.GlobalShortcuts
   │
   ▼
XDG Desktop Portal
   │
   ▼
desktop/backend implementation
   │
   ▼
Wayland compositor

The portal specification currently documents version 2. 
Flatpak

Do not use:

pynput
XGrabKey
global X11 hooks

for the primary path.

18. Shortcut lifecycle
Daemon startup
      │
      ▼
CreateSession
      │
      ▼
Bind("Marina Push-To-Talk", "<Super>space")
      │
      ▼
Wait Activated
      │
      ▼
StartRecording()
      │
      ▼
Wait Deactivated
      │
      ▼
StopRecording()

For a toggle mode:

Activated
  ↓
if IDLE → StartRecording
if SPEAKING → Cancel
if LISTENING → StopRecording

For push-to-talk:

Activated → StartRecording
Deactivated → StopRecording

I would support both.

19. chatgpt-cli IPC

The AI router should be completely outside the audio daemon.

Use:

Unix domain socket

rather than spawning a subprocess for every request.

Architecture:

MarinaAI
    │
    │ UDS
    ▼
chatgpt-cli daemon
    │
    ├── Groq
    ├── OpenRouter
    ├── ChatGPT browser automation
    └── specialist agents

Protocol should be newline-delimited JSON or preferably length-prefixed CBOR if you need very high throughput.

For simplicity:

JSON
{
  "id": 9182,
  "generation": 42,
  "method": "chat.stream",
  "model": "auto",
  "messages": [
    {
      "role": "user",
      "content": "..."
    }
  ]
}

Streaming:

JSON
{"id":9182,"generation":42,"type":"token","text":"The"}
{"id":9182,"generation":42,"type":"token","text":" answer"}
{"id":9182,"generation":42,"type":"token","text":" is"}
{"id":9182,"generation":42,"type":"token","text":"..."}
{"id":9182,"generation":42,"type":"done"}

Cancellation:

JSON
{
  "id": 9182,
  "generation": 42,
  "method": "cancel"
}

The generation ID should be present on every message.

20. Provider abstraction

Don't let MarinaAI know anything about Groq/OpenRouter internals.

Use:

Rust
trait IntelligenceProvider {
    fn stream(
        &self,
        request: Request,
        cancel: CancellationToken,
    ) -> ResponseStream;
}

Then:

ProviderRouter
├── GroqProvider
├── OpenRouterProvider
├── BrowserChatGPTProvider
└── MultiAgentProvider

The provider IDs in your prompt can be configuration values, e.g.:

TOML
[router]
strategy = "latency-first"


[providers.groq]
enabled = true


[providers.openrouter]
enabled = true


[providers.browser]
enabled = true

I would not hard-wire claims such as "450 T/s" or "400+ models" into the architecture. Those are mutable provider capabilities; the router should measure actual latency/availability and use configuration/discovery rather than architectural assumptions.

21. Intelligence routing

A good router policy is:

                 Request
                    │
                    ▼
             ┌─────────────┐
             │ classify    │
             └──────┬──────┘
                    │
       ┌────────────┼─────────────┐
       ▼            ▼             ▼
    simple       research       complex
       │            │             │
       ▼            ▼             ▼
    fastest      specialist     multi-agent
    provider     providers       synthesis
       │            │             │
       └────────────┴─────────────┘
                    │
                    ▼
              response stream

For voice, optimize for:

first-token latency

rather than:

maximum eventual model quality

A voice assistant should be able to say:

"Yes —"

within ~200 ms even if the full answer takes several seconds.

22. Audio + reasoning concurrency

This is where MarinaAI can feel dramatically faster.

Suppose:

LLM emits:


"Yes, I can do that. The important part is..."

Don't wait.

Token stream
      │
      ├── "Yes,"
      ├── " I"
      ├── " can"
      ├── " do"
      ├── " that."
      │
      ▼
SentenceReady
      │
      ▼
Piper immediately

Meanwhile:

LLM continues:
"The important part is..."

So:

            LLM
             │
       ┌─────┴─────┐
       ▼           ▼
 Sentence 1     Sentence 2
       │           │
       ▼           ▼
     Piper       buffer
       │
       ▼
    playback

That is the fundamental mechanism for low TTFA.

23. Memory discipline

The Python WAV problem should disappear entirely.

Never record:

Vec<f32> containing entire conversation

unless explicitly requested.

Normal operation:

microphone
   ↓
ring buffer
   ↓
Whisper
   ↓
discard

Memory should be approximately:

constant
+
model memory
+
bounded queues

not:

O(conversation_duration)

If recording persistence is requested:

explicit recording session
    ↓
bounded/chunked writer
    ↓
configured retention policy

Never silently create WAV files.

24. Audio levels

Use an RMS/peak detector on the audio worker:

Rust
let rms = (sum_sq / samples.len() as f32).sqrt();
let level = (rms * gain).clamp(0.0, 1.0);

Smooth it:

level[n] =
    attack * current
    +
    release * previous

Then publish at:

20–30 Hz

The GNOME extension doesn't need 48,000 audio events/sec.

25. Project layout

I'd structure the repository:

marina/
├── Cargo.toml
├── crates/
│   ├── marina-core/
│   │   ├── state.rs
│   │   ├── generation.rs
│   │   └── events.rs
│   │
│   ├── marina-audio/
│   │   ├── capture.rs
│   │   ├── playback.rs
│   │   ├── ring.rs
│   │   ├── vad.rs
│   │   └── levels.rs
│   │
│   ├── marina-stt/
│   │   ├── whisper.rs
│   │   ├── cloud.rs
│   │   └── streaming.rs
│   │
│   ├── marina-tts/
│   │   ├── piper.rs
│   │   └── scheduler.rs
│   │
│   ├── marina-tokenizer/
│   │   ├── sentence.rs
│   │   └── markdown.rs
│   │
│   ├── marina-dbus/
│   │   ├── interface.rs
│   │   └── portal.rs
│   │
│   └── marina-router/
│       └── chatgpt_cli.rs
│
├── daemon/
│   └── main.rs
│
├── gnome-extension/
│   ├── extension.js
│   ├── metadata.json
│   ├── stylesheet.css
│   └── schemas/
│
├── systemd/
│   └── marina.service
│
└── tests/
    ├── tokenizer/
    ├── audio/
    ├── cancellation/
    └── integration/
26. Systemd user service

Run the daemon as a user service:

systemd --user
       │
       ▼
marina.service
       │
       ├── session D-Bus
       ├── PipeWire
       └── XDG portal

This is preferable to having the GNOME extension launch the daemon.

The extension becomes a client, not a process supervisor.

That gives you:

daemon starts independently
GNOME restarts → daemon survives
Shell extension crashes → audio service survives
extension disabled → CLI/D-Bus clients still work
27. Security model

Because MarinaAI has microphone and clipboard access, make the boundaries explicit.

Local default
Microphone
   ↓
local STT
   ↓
local transcript

No cloud request.

Cloud opt-in

Only after configuration:

Microphone
   ↓
local STT
   ↓
transcript
   ↓
cloud LLM

If cloud STT is selected:

Microphone
   ↓
explicit cloud-STT provider

The UI should visibly distinguish:

● Local
● Cloud

rather than making the privacy boundary invisible.

28. Clipboard injection

I would actually avoid putting arbitrary clipboard reads inside the daemon.

Instead:

GNOME extension
    │
    ▼
GDK/Clutter clipboard
    │
    ▼
InjectClipboard(text)

Then Marina receives exactly the text the user chose to inject.

This creates a much clearer security model than giving the daemon unrestricted clipboard scraping behavior.

29. Error handling

Use typed errors:

Rust
enum MarinaError {
    Audio(AudioError),
    Stt(SttError),
    Tts(TtsError),
    Router(RouterError),
    Dbus(zbus::Error),
    Cancelled,
    InvalidState,
}

Map them to:

D-Bus Error
    ↓
UI notification


tracing
    ↓
journalctl


metrics
    ↓
internal diagnostics

No panic should be capable of taking down the audio subsystem.

For particularly critical audio code, contain failures at the worker boundary and restart the affected worker.

30. Observability

Build latency instrumentation into v1.

Every interaction gets:

generation_id
request_id

Record:

t0 = shortcut activated
t1 = first audio frame
t2 = speech detected
t3 = first partial STT
t4 = final STT
t5 = LLM request
t6 = first LLM token
t7 = first sentence
t8 = Piper started
t9 = first PCM
t10 = first PipeWire playback
t11 = response complete

Then calculate:

capture_latency
stt_latency
llm_ttft
sentence_latency
tts_startup
audio_ttfa
total_latency

Your critical metric is:

t10 - t0

not just Whisper benchmark speed.

31. Benchmarks

Create a benchmark matrix:

Machine	STT	Quant	Backend	TTSTT	LLM TTFT	Piper	TTFA
CPU A	tiny	Q5	AVX2				
CPU A	base	Q5	AVX2				
CPU B	base	Q5	AVX512				
NVIDIA	base	Q5	CUDA				
AMD	base	Q5	Vulkan				

The current whisper.cpp codebase explicitly exposes CPU feature detection including AVX512 and multiple GPU backends, so this kind of hardware-adaptive selection is realistic. 
GitHub
+1

32. Migration roadmap
Phase 0 — Freeze the Python prototype

Do not attempt a big-bang rewrite.

First freeze:

existing Python
      │
      ├── expected behavior tests
      ├── provider tests
      ├── transcript fixtures
      └── response fixtures

Create golden tests for:

"Hello."
"Dr. Smith arrived."
"Use 3.14, not 3.1."
"e.g. this works."
"```rust ... ```"
Phase 1 — Rust audio engine

Build only:

PipeWire capture
      ↓
SPSC
      ↓
level meter

Then:

SPSC
      ↓
PipeWire playback

Success criteria:

30-minute run
0 underruns
0 allocations in RT callback
0 deadlocks
bounded RSS

Do this before Whisper.

Phase 2 — local Whisper

Add:

PipeWire
 ↓
SPSC
 ↓
VAD
 ↓
Whisper

No LLM yet.

Measure:

speech endpoint → transcript

Test:

tiny.en
base.en
quantized variants
AVX2
AVX512
CUDA
Vulkan

whisper.cpp already supports the relevant CPU/GPU execution paths. 
GitHub
+1

Phase 3 — sentence streaming

Implement:

token stream
    ↓
SentenceParser
    ↓
SentenceReady

Create a large fixture suite.

This should be deterministic:

input token sequence
       ↓
exact sentence sequence

No timing dependence.

Phase 4 — Piper

Add:

SentenceReady
    ↓
Piper
    ↓
PCM
    ↓
playback SPSC

Then test:

sentence 1
sentence 2
sentence 3

with synthesis and playback overlapped.

Phase 5 — generation/cancellation

Before integrating the network router, make this bulletproof:

speak
 ↓
barge-in
 ↓
cancel
 ↓
zero audible stale PCM

Stress:

cancel at sentence start
cancel mid-Piper
cancel between sentences
cancel while LLM streaming
cancel while STT running
cancel repeatedly
Phase 6 — chatgpt-cli UDS

Replace direct API clients with:

Marina
  │
  ▼
UDS
  │
  ▼
chatgpt-cli

Then remove all provider-specific code from Marina.

This is an important architectural boundary.

Phase 7 — D-Bus

Expose:

StartRecording
StopRecording
Cancel
InjectClipboard
StateChanged
TranscriptReady
AudioLevel

Test using:

gdbus
busctl

before touching GNOME Shell.

Phase 8 — Global shortcuts

Implement the XDG Global Shortcuts portal.

The portal is explicitly intended for global shortcuts independent of focused application state. 
Flatpak

Test:

GNOME terminal
Firefox
Wayland native application
fullscreen application
unfocused Marina
Phase 9 — GNOME extension

Only now add:

top bar
status
visualizer
model selector
cancel

The extension should be intentionally thin.

Ideally:

GNOME extension ≈ 500–1000 lines
Marina daemon ≫ extension

not the reverse.

Phase 10 — production hardening

Add:

systemd user service
journald logging
metrics
automatic worker restart
model management
configuration
permissions
privacy indicator
upgrade mechanism

Then perform 8–24 hour soak tests.

33. Final production topology

The architecture I would actually ship is:

                           WAYLAND
                              │
                   XDG Global Shortcuts
                              │
                              ▼
┌─────────────────────── GNOME Shell ──────────────────────┐
│                                                          │
│                    Marina Extension                     │
└──────────────────────────┬───────────────────────────────┘
                           │ D-Bus
                           ▼
┌────────────────────── MARINA DAEMON ──────────────────────┐
│                                                          │
│              ┌──── Control Plane ────┐                  │
│              │ Tokio                 │                  │
│              │ D-Bus                 │                  │
│              │ Portal                │                  │
│              │ State machine         │                  │
│              └─────────┬─────────────┘                  │
│                        │                                 │
│              ┌─────────▼─────────────┐                  │
│              │ Speech Plane          │                  │
│              │                       │                  │
│              │ VAD                   │                  │
│              │ Whisper               │                  │
│              │ Sentence parser      │                  │
│              └─────────┬─────────────┘                  │
│                        │                                 │
│                  UDS streaming                           │
│                        │                                 │
│              ┌─────────▼─────────────┐                  │
│              │ chatgpt-cli           │                  │
│              │ Provider router       │                  │
│              └─────────┬─────────────┘                  │
│                        │                                 │
│              ┌─────────▼─────────────┐                  │
│              │ TTS Scheduler         │                  │
│              │ Piper                 │                  │
│              └─────────┬─────────────┘                  │
│                        │                                 │
│                  bounded SPSC                           │
│                        │                                 │
│              ┌─────────▼─────────────┐                  │
│              │ REAL-TIME AUDIO       │                  │
│              │                       │                  │
│              │ PipeWire capture      │                  │
│              │ PipeWire playback     │                  │
│              │ lock-free queues      │                  │
│              │ atomics only          │                  │
│              └───────────────────────┘                  │
└──────────────────────────────────────────────────────────┘
The five architectural rules I would treat as non-negotiable

PipeWire/RT callbacks never touch Tokio, D-Bus, locks, allocations or network code.

All queues are bounded. No unbounded audio, transcript, TTS or token buffers.

Every interaction has a generation ID, making stale audio/tokens harmless.

STT → LLM → TTS is genuinely streaming, rather than three sequential blocking stages.

GNOME is a client of Marina, not the owner of Marina.

That gives you a much stronger architecture than simply translating the Python prototype into Rust. The important transformation is from a threaded application into a real-time data plane + asynchronous control plane + streaming intelligence plane.

For the Linux-specific pieces, the current native foundations are solid: PipeWire has maintained Rust bindings, zbus provides modern async D-Bus interfaces, GNOME's extension model is GJS-based, and the XDG portal has a dedicated global-shortcuts interface designed specifically for focus-independent shortcuts. 
Flatpak
+3
PipeWire
+3
Docs.rs
+3

Suggested implementation order

If I were leading the rewrite, I would not start with the GNOME extension or LLM integration. I would build these vertical slices in exactly this order:

1. PipeWire RT capture/playback
2. Lock-free queues + underrun instrumentation
3. VAD
4. whisper.cpp local streaming STT
5. deterministic cancellation/generation system
6. streaming sentence parser
7. Piper streaming playback
8. chatgpt-cli UDS protocol
9. D-Bus API
10. XDG Global Shortcuts
11. GNOME extension
12. provider/router optimization
13. performance + privacy hardening

That order means you can prove the hardest engineering property—glitch-free deterministic audio under cancellation—before adding the much easier desktop/UI layers.