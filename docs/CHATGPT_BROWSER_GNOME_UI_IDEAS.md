MarinaAI is a particularly interesting UI problem because I would not treat it as “a chat application with a small overlay.” I’d treat it as a desktop interaction layer with a chat application attached to it.

The architectural principle I’d aim for is:

Ambient by default, intentional on demand, native when expanded.

That leads naturally to two related but technically different surfaces.

1. Ambient UI: make the assistant feel like part of the desktop

I would avoid a persistent floating chat bubble. It will eventually become wallpaper.

Instead, give MarinaAI a very small visual state machine:

                 ┌───────────────┐
                 │    Dormant    │
                 │ almost unseen │
                 └───────┬───────┘
                         │ hotkey / wake word
                         ▼
                 ┌───────────────┐
                 │   Listening   │
                 │ audio-reactive│
                 └───────┬───────┘
                         │ speech ends
                         ▼
                 ┌───────────────┐
                 │   Thinking    │
                 │ subtle motion │
                 └───────┬───────┘
                         ▼
                 ┌───────────────┐
                 │   Speaking    │
                 │ waveform/glow │
                 └───────┬───────┘
                         │
                  user interacts
                         ▼
                 ┌───────────────┐
                 │   Expanded    │
                 └───────────────┘

The important part is that the UI communicates state without demanding attention.

A. The "Marina Island"

My favorite concept would be a tiny dynamic island/pill near the top-center or near the active workspace edge.

Dormant:

             ·

Listening:

          ╭──────────╮
          │  ◉ ~~~   │
          ╰──────────╯

Thinking:

          ╭──────────╮
          │  ◉ ···   │
          ╰──────────╯

Speaking:

          ╭──────────╮
          │  ◉ ≋≋≋   │
          ╰──────────╯

But don't make it permanently visible at full opacity.

For example:

dormant → tiny 6–10 px indicator

listening → expand to ~100–160 px

thinking → subtle animated dot/ring

speaking → audio-reactive waveform

user moves toward it → reveal controls

mouse leaves → collapse again

This follows GNOME's own general principle for overlaid controls: use them when useful, but don't obscure the content users are working with. 
GNOME Developer

2. Separate "visual presence" from "input surface"

This is probably the most important technical design decision.

Don't make your entire overlay interactive.

Instead:

┌─────────────────────────────────────────────┐
│        FULLSCREEN TRANSPARENT SURFACE       │
│                                             │
│                  [ MARINA ]                 │
│                    ↑                        │
│              interactive island             │
│                                             │
└─────────────────────────────────────────────┘

The majority of the surface should be input-transparent.

Only the actual island/buttons receive pointer input.

That gives you:

click-through everywhere else

no accidental interception of applications

tiny interaction target

ability to dynamically change which regions are interactive

GTK itself has a pass-through concept in the older GDK API, where input can behave as though the transparent window isn't present. 
https://docs.gtk.org

On Wayland, however, I'd avoid designing Marina around X11-style global-window tricks. Build the compositor integration around the protocols actually available to you.

3. Wayland: investigate layer-shell first

For compositors supporting wlr-layer-shell, this is almost exactly the conceptual primitive Marina wants.

The protocol is specifically designed for desktop-layer surfaces such as panels, notifications and other shell-like UI. It provides:

background

bottom

top

overlay

layers

edge/corner anchoring

margins

exclusive zones

keyboard-interactivity modes

surfaces that can be mapped/unmapped dynamically. 
Wayland

That means you can conceptually implement:

MarinaAmbientSurface
       │
       ├── transparent background
       ├── overlay/top layer
       ├── no exclusive zone
       ├── keyboard_interactivity = none
       └── interactive island region

The keyboard_interactivity = none mode is especially relevant: layer-shell explicitly describes it as appropriate for desktop widgets that don't need keyboard focus. 
Wayland

But there's a major caveat

Don't assume GNOME Shell behaves like wlroots compositors.

wlr-layer-shell is not a universal Wayland protocol. GNOME's compositor is Mutter, and you should expect a different integration strategy there.

So I'd explicitly build a compositor abstraction:

                  Marina UI
                     │
             AmbientSurface API
                     │
        ┌────────────┼────────────┐
        │            │            │
      GNOME        wlroots      X11
      backend      backend      backend
        │            │            │
      Mutter      layer-shell   X11 window

This is much healthier than allowing Wayland-specific assumptions to leak into your UI code.

4. GNOME-native route: Shell extension vs standalone app

I'd seriously consider a tiny GNOME Shell extension as an optional integration component.

Not because extensions are inherently better, but because Mutter/GNOME Shell is the thing that actually owns the desktop shell.

Possible architecture:

                Marina daemon
                     │
          ┌──────────┴──────────┐
          │                     │
     GTK/libadwaita         IPC/D-Bus
     companion UI              │
                                ▼
                       Marina GNOME Shell
                           extension
                                │
                         desktop overlay

The extension could handle things that a normal application cannot reliably do in GNOME:

shell-level positioning

shell-native animations

workspace awareness

panel integration

GNOME-specific shortcuts/actions

potentially better understanding of monitors/workspaces

Meanwhile, do not put the AI engine inside the extension.

Keep the extension incredibly thin.

Something like:

Extension
    ↓
D-Bus / Unix socket
    ↓
Marina daemon
    ↓
STT / LLM / TTS / providers

That keeps the GNOME-specific component replaceable.

GNOME Shell itself exposes application/action abstractions through its Shell API, so there is precedent for shell-level components communicating with applications/actions rather than embedding application logic into the shell. 
GNOME Pages

5. X11 should be a separate backend

On X11 you have considerably more freedom.

You can create a:

override-redirect
transparent
always-on-top
input-transparent
ARGB

window and manipulate it directly.

But don't architect the product around X11's capabilities.

Think:

                Marina UI abstraction
                       │
          ┌────────────┴────────────┐
          │                         │
       Wayland                     X11
     capabilities               capabilities

The UI should degrade gracefully when a compositor doesn't provide some capability.

For example:

Capability	GNOME Wayland	wlroots Wayland	X11
Ambient overlay	✓/extension	✓ layer-shell	✓
Click-through	compositor-dependent	✓ designable	✓
Edge anchoring	Shell integration	layer-shell	✓
Global hotkeys	Shell/portal strategy	compositor-dependent	easier
Workspace awareness	GNOME APIs	compositor-dependent	WM-dependent
Pixel-perfect control	limited	good	excellent

That capability model will save you an enormous amount of pain later.

6. Don't make the island a mini chat window

A common mistake would be:

        ┌────────────────────┐
        │ Marina             │
        │                    │
        │ Hello! Here's...   │
        │                    │
        │                    │
        │ [Ask something]    │
        └────────────────────┘

That's just a bad chat window.

Instead:

Ambient response
                 ╭──────────────╮
                 │ ◉  Marina    │
                 │    Speaking  │
                 ╰──────────────╯

Then perhaps after speaking:

                 ╭──────────────────╮
                 │ ◉  12 words      │
                 │ "The build failed│
                 │  because..."     │
                 ╰──────────────────╯

And only if the user asks for more:

                 [Open full response ↗]

The overlay should communicate, not contain.

7. Interaction should have a "reveal ladder"

I'd use progressive disclosure.

Level 0 — Ambient

Almost invisible.

      ◉
Level 1 — State
      ◉ ≋
   Listening
Level 2 — Quick actions

When explicitly hovered/focused:

       ┌─────────────────────┐
       │  ◉ Marina           │
       ├─────────────────────┤
       │ Stop  │ Pause │ ↗   │
       └─────────────────────┘
Level 3 — Response preview
       ┌─────────────────────────────┐
       │ Marina                       │
       │ Here's what happened...      │
       │                             │
       │ [Copy] [Continue] [Open ↗]  │
       └─────────────────────────────┘
Level 4 — Companion

Full application.

This gives the user a very strong mental model:

I never have to manage Marina. I only interact with Marina when I choose to.

8. Make the transition into the companion window feel continuous

This is where you can make Marina feel much more polished than a conventional Linux application.

Don't:

overlay disappears
     ↓
random window appears

Instead:

             ┌─────────┐
             │ Marina  │
             └────┬────┘
                  │
                  │ expands
                  ▼
       ╭─────────────────────╮
       │ Marina              │
       │                     │
       │ conversation        │
       │                     │
       ╰─────────────────────╯

The visual identity should remain constant:

same accent color

same avatar/mark

same animation language

same typography

same conversation state

same current response

Think of the overlay as the collapsed state of the application, not a separate application.

9. The companion window should be aggressively GNOME-native

For the full interface, I would strongly favor:

GTK4 + Libadwaita

rather than trying to reproduce a web UI.

AdwApplicationWindow is designed as the Libadwaita application-window primitive and integrates with GTK's application/action/shortcut model. 
GNOME Pages

A good structure might be:

AdwApplicationWindow
│
├── HeaderBar
│   ├── Marina
│   ├── model selector
│   └── menu
│
└── AdwNavigationSplitView
    │
    ├── Sidebar
    │   ├── conversations
    │   ├── prompts
    │   └── providers
    │
    └── ConversationView
        │
        ├── message
        ├── code block
        ├── tool call
        └── composer

Don't make settings a giant web-style dashboard.

Use GNOME's navigation patterns and adaptive layouts.

10. Conversation UI: optimize for developers

Marina's full UI should be much more like a developer notebook than ChatGPT's generic chat UI.

For example:

┌───────────────────────────────────────────────────┐
│ Marina                          llama.cpp ▾       │
├───────────────┬───────────────────────────────────┤
│ Conversations │                                   │
│               │  You                              │
│ Project A     │  "Why does this Wayland window   │
│ Project B     │   steal focus?"                   │
│ Linux         │                                   │
│               │  Marina                            │
│               │  Explanation...                   │
│               │                                   │
│               │  ┌─────────────────────────────┐  │
│               │  │ C                            │  │
│               │  │ wl_surface...               │  │
│               │  │                             │  │
│               │  │                    [Copy]   │  │
│               │  └─────────────────────────────┘  │
│               │                                   │
├───────────────┴───────────────────────────────────┤
│ Ask Marina...                              🎙  ↗  │
└───────────────────────────────────────────────────┘
Code blocks deserve first-class treatment

Don't make "copy" a tiny icon hidden in a hover toolbar.

Use:

┌─────────────────────────────┐
│ bash                        │
│                             │
│ $ ./build.sh                │
│                             │
│                    [Copy]   │
└─────────────────────────────┘

After clicking:

                    [✓ Copied]

No dialog.

No confirmation.

11. Model/provider selection should be a "command center"

Instead of a huge settings page:

Model:
[ Claude ▼ ]


Provider:
[ OpenRouter ▼ ]

I'd build a compact provider popover:

┌────────────────────────────────────┐
│ Model                               │
│                                    │
│ ● Local                            │
│   Qwen 3                          │
│                                    │
│ ○ Anthropic                        │
│   Claude                           │
│                                    │
│ ○ OpenAI                           │
│   GPT                              │
│                                    │
│ ○ Custom                           │
│   localhost:11434                  │
└────────────────────────────────────┘

The key distinction should be:

Provider
   ↓
Model
   ↓
Capabilities

because eventually users will want:

model A for conversation

model B for coding

local model when offline

cloud model for reasoning

different STT/TTS providers

12. Hotkeys need to be a first-class feature

I'd support a small set of semantic actions rather than hardcoding keyboard combinations:

Marina actions


Push-to-talk              Super+Space
Toggle listening           Super+Shift+Space
Open Marina                Super+M
Stop speaking              Escape
Open last response         Super+Shift+M
Quick command              Super+Alt+Space

Then let users remap them.

Libadwaita already has application-level shortcut infrastructure and a dedicated AdwShortcutsDialog; current documentation also supports application-provided shortcut dialogs. 
GNOME Pages
+1

For a power-user application, I'd go further and provide:

Shortcut recorder


Press keys...


[ Super ] + [ Space ]


✓ Available

And show conflicts:

⚠ Super+Space


GNOME Shell already uses this shortcut.


[Choose another] [Use anyway]
13. Radial menus: useful, but only for one thing

I wouldn't make Marina's main navigation radial.

Radial menus are fantastic for ephemeral actions.

For example:

                 Copy
                  ↑
                  │
        Explain ← ◉ → Continue
                  │
                  ↓
                Open

Trigger:

hold Marina hotkey
       ↓
radial actions appear
       ↓
release toward action

That could be excellent for power users.

Especially actions such as:

explain selected text

summarize

translate

copy

open conversation

stop

regenerate

But I would keep the companion window conventional.

14. A very interesting feature: selection-aware Marina

For developers, this could become one of Marina's killer features.

Imagine selecting:

C
wl_surface_commit(surface);

Then:

             ╭───────────────────────╮
             │ ◉ Marina              │
             │ Explain  │ Fix │ Ask  │
             ╰───────────────────────╯

Or hotkey:

Ctrl+Alt+M

→

"What does this code do?"
"Find the bug"
"Optimize this"
"Write tests"

The assistant doesn't need to permanently occupy screen real estate.

The user's selection becomes the UI.

15. Edge HUDs could be better than a central island

You could offer multiple presentation modes:

Island

Best for voice.

                 ◉ ≋
Edge HUD

Best for developers.

┌──────────────────────────────────────────────┐
│                                              │
│                                              │
│                                    ┌───────┐ │
│                                    │ Marina│ │
│                                    │  ≋≋   │ │
│                                    └───────┘ │
└──────────────────────────────────────────────┘
Corner widget

Best for long-running tasks.

┌──────────────────────────────────────────────┐
│                                              │
│                                              │
│                                    ╭──────╮  │
│                                    │  ◉   │  │
│                                    ╰──────╯  │
└──────────────────────────────────────────────┘
OSD

Best for transient actions:

              ┌───────────────────┐
              │ ✓ Copied to       │
              │   clipboard       │
              └───────────────────┘

Let users select the mode.

16. Be careful with "glassmorphism"

I'd use translucency sparingly.

The Linux desktop is not iOS.

A heavy:

blur(40px)
rgba(255,255,255,.15)

aesthetic can look spectacular in screenshots and terrible while reading code for eight hours.

I'd prefer:

GNOME-native surface
+ slight translucency
+ subtle border
+ accent glow
+ strong contrast

rather than:

giant blurred glass rectangle

In particular, respect:

dark/light preference

high contrast

reduced motion

font scaling

accessibility

compositor limitations

Libadwaita's styling system is also designed around system appearance and contrast preferences, rather than requiring an application to invent its own entire visual system. 
GNOME Pages

17. Don't animate everything

Animation should represent state transitions, not decoration.

Good:

Listening
    ◉
   ↗ ↘
audio waveform

Good:

Thinking
    · · ·

Good:

Overlay → window
       expands

Bad:

permanent breathing
floating
rotating
particles
blur changes
glowing

The latter will become visual noise.

I'd define a strict animation budget:

Dormant       0 animation
Listening     audio-reactive
Thinking      1 subtle loop
Speaking      audio-reactive
Transition    200–300ms
Dismiss       120–180ms

And a reduced-motion mode that largely disables it.

18. Architecture I'd seriously consider

I'd split Marina into five layers:

┌──────────────────────────────────────────────┐
│                  UI Layer                    │
│                                              │
│ GTK4 / Libadwaita       Ambient renderer     │
│ companion window        overlay backend      │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│              Interaction Layer               │
│                                              │
│ actions / shortcuts / selection / voice     │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│                Marina Core                   │
│                                              │
│ conversations / state / tools / context     │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│             AI Provider Layer                │
│                                              │
│ OpenAI / Anthropic / local / Ollama / etc.  │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│             Desktop Integration              │
│                                              │
│ GNOME / Wayland / X11 / portals / D-Bus     │
└──────────────────────────────────────────────┘

The crucial bit is that the conversation engine should know nothing about GTK, GNOME Shell, Wayland, or X11.

19. Use an explicit UI state/event protocol

I'd make the UI communicate with the core through something like:

AmbientState {
    mode:
        dormant
        listening
        thinking
        speaking
        error


    transcript_preview
    response_preview


    can_stop
    can_pause
    has_full_response
}

And events:

USER_WAKE
USER_DISMISS
USER_EXPAND
USER_STOP
USER_PAUSE
USER_OPEN_CONVERSATION
USER_COPY
USER_QUICK_ACTION

Then:

             Core
              │
              │ events
              ▼
        ┌─────────────┐
        │ UI State    │
        │ Machine     │
        └──────┬──────┘
               │
        ┌──────┴──────┐
        ▼             ▼
    Ambient UI    Companion UI

That makes it possible to replace the ambient implementation without touching the AI system.

20. Consider D-Bus as the desktop-facing API

For a Linux desktop application, D-Bus is worth considering as the IPC/control boundary.

For example:

org.marina_ai.Marina


/Marina
    Listen()
    Stop()
    Toggle()
    OpenWindow()
    GetState()


/Marina/Conversation/123
    SendMessage()
    Cancel()
    Regenerate()

Then:

Bash
gdbus call ...

could theoretically control Marina.

This opens up some fun possibilities:

GNOME Shell extension
        │
        ├── D-Bus
        │
Other applications ── D-Bus ── Marina
        │
Scripts ──────────────┘

Power users could automate Marina without needing your GUI.

21. Think in terms of "actions", not screens

This could be one of MarinaAI's strongest differentiators.

Expose actions such as:

marina listen
marina ask "..."
marina explain-selection
marina summarize-selection
marina stop
marina open
marina model

Then the GUI, GNOME Shell extension, CLI, hotkeys, and external integrations all become different frontends to the same action system.

Architecture:

             ┌─────────────┐
             │   Actions   │
             └──────┬──────┘
                    │
       ┌────────────┼─────────────┐
       ▼            ▼             ▼
     GUI          Shell          CLI
       │            │             │
       └────────────┼─────────────┘
                    ▼
               Marina Core

That's a very Linux-y design.

22. A really compelling workflow for developers

Imagine this sequence:

1. User is coding

Nothing visible.

VS Code / Neovim / GNOME Terminal
2. User presses hotkey
               ◉
3. Marina starts listening
            ╭──────────╮
            │ ◉ ≋≋≋    │
            │ Listening │
            ╰──────────╯

No focus is stolen.

4. User speaks

"Why does this GTK window keep getting focus?"

5. Marina thinks
            ◉ ···
6. Marina responds
            ╭──────────────────╮
            │ ◉                │
            │ It may be caused │
            │ by...             │
            │                  │
            │ [Open response ↗]│
            ╰──────────────────╯
7. User presses Open

The island morphs into:

┌───────────────────────────────────────────────┐
│ Marina                             Qwen 3 ▾  │
├───────────────────────────────────────────────┤
│                                               │
│ It may be caused by...                        │
│                                               │
│ ┌───────────────────────────────────────────┐ │
│ │ Wayland / GTK explanation                 │ │
│ │                                           │ │
│ │                         [Copy] [Insert]   │ │
│ └───────────────────────────────────────────┘ │
│                                               │
├───────────────────────────────────────────────┤
│ Ask a follow-up...                     🎙     │
└───────────────────────────────────────────────┘

And the conversation is already there.

No "open application → find conversation → scroll → find answer."

That continuity is what makes the two UIs feel like one product.

23. One particularly ambitious idea: "context halos"

For developers, Marina could visually attach itself to the thing the user is talking about.

For example, if Marina is invoked while text is selected:

        selected code
        ┌─────────────┐
        │ foo(bar);   │
        └─────────────┘
              │
              │
             ◉ Marina

The ambient UI appears near the context, rather than at a fixed screen position.

But only do this when the invocation is explicitly contextual.

Otherwise, the UI should have a stable location.

This prevents the assistant from becoming unpredictable.

24. I'd define three interaction modes

Rather than one UI trying to do everything:

Voice mode
Hotkey
  ↓
Island
  ↓
Speak
  ↓
Answer
  ↓
Dismiss

Minimal UI.

Quick-action mode
Select text
  ↓
Hotkey
  ↓
Radial / pill
  ↓
Explain / fix / summarize

Contextual UI.

Deep-work mode
Open Marina
  ↓
Full Libadwaita window
  ↓
Multi-turn conversation
  ↓
Code / files / models / settings

Full UI.

This gives each interface a clear job.

25. One important Wayland reality: don't promise universal overlay semantics

This is worth designing into the product documentation from day one.

Wayland intentionally moves a lot of authority from applications to compositors.

So Marina should have a capability matrix like:

                  GNOME      wlroots       X11
------------------------------------------------
Ambient UI          ✓          ✓            ✓
Click-through      backend    ✓            ✓
Global hotkey      GNOME      compositor    WM
Workspace info     ✓          varies       varies
Layer surface      GNOME      layer-shell   n/a
Shell extension    ✓          n/a           n/a

For wlroots-based environments, layer-shell is a very strong foundation because it explicitly supports desktop-layer surfaces and input/keyboard semantics. 
Wayland

Don't try to emulate every compositor-specific capability behind fake abstractions. Instead expose capabilities:

DesktopCapabilities {
    overlay
    click_through
    global_shortcuts
    workspace_awareness
    selection_context
    shell_integration
}

Then Marina can gracefully adapt.

26. My preferred implementation stack

If I were starting Marina's UI architecture today, I'd investigate:

Companion

GTK4 + Libadwaita

Strongest fit for a GNOME-native Linux application.

Core

Rust would be an excellent fit if the existing project permits it:

Rust core
├── state machine
├── IPC
├── provider abstraction
├── audio
└── desktop integration
GNOME

Optional:

GNOME Shell extension

Only for genuinely shell-level functionality.

Wayland

Backend abstraction with:

wlr-layer-shell where available

rather than attempting to make it the universal Wayland solution. The protocol's layer/anchor/input semantics map unusually well to Marina's ambient UI requirements. 
Wayland

X11

Dedicated transparent/override-redirect overlay backend.

IPC

D-Bus or a small local Unix-socket protocol, with D-Bus being particularly attractive for desktop integration.

27. And I'd make one product decision very explicit

Never let Marina's ambient UI become a notification system.

The assistant should almost never say:

"HEY! LOOK AT ME."

Instead:

"I'm here if you need me."

That's the difference between an assistant and another desktop widget.

The ideal Marina experience is almost paradoxical:

You should sometimes forget that Marina is running.

Then, when you press the hotkey, it should feel like the desktop suddenly acquired an extra capability.

The architecture I'd prototype first

If I were contributing directly to MarinaAI, my first prototype would be:

                         ┌──────────────────┐
                         │   Marina Core    │
                         │                  │
                         │ conversation     │
                         │ STT / LLM / TTS  │
                         │ actions          │
                         └────────┬─────────┘
                                  │
                              D-Bus/IPC
                                  │
                 ┌────────────────┴───────────────┐
                 │                                │
         ┌───────▼────────┐              ┌────────▼────────┐
         │ AmbientBackend │              │ CompanionWindow │
         │                │              │                 │
         │ GNOME Shell    │              │ GTK4            │
         │ layer-shell    │              │ Libadwaita      │
         │ X11            │              │                 │
         └───────┬────────┘              └─────────────────┘
                 │
                 ▼
        ┌─────────────────────┐
        │ Ambient State Machine│
        │                     │
        │ dormant             │
        │ listening           │
        │ thinking            │
        │ speaking            │
        │ expanded            │
        └─────────────────────┘

And I'd build one polished experience before building ten UI concepts:

Super+Space → tiny island → voice interaction → subtle response → island morphs into Libadwaita conversation window.

If that transition feels magical, Marina has the foundation for something genuinely distinctive.

The strongest design idea, in my view, isn't glassmorphism, radial menus, or even the island itself. It's making the ambient surface and the full application two zoom levels of the same interaction model. The user should never feel that they've switched applications; they've simply asked Marina to reveal more of itself.