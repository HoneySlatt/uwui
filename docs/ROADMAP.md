# uwui's roadmap

uwui's direction: what it is, the quality bar it is held to, the decisions still open, and its
stages. Its code still lives in [SlimeEngine](https://github.com/HoneySlatt/SlimeEngine), in
`crates/uwui` and `crates/uwui-render`, until SlimeEngine's Stage 6d moves it here
([ADR-0194](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0194-stage-6d-uwui-leaving-the-engine.md)).
Until then, uwui's decisions are SlimeEngine's ADRs, linked below by their numbers.

Update this file when a stage is reshaped, a budget changes, or an open decision is taken.

## 1. What uwui is

A UI framework in Rust, GPU-rendered, under MIT OR Apache-2.0. Its 1.0 is for its owner's own
projects, on Linux, Windows and Android phones; the public launch, macOS whole, the web, televisions,
iOS and tvOS come after it ([ADR-0353](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0353-uwuis-1-0-for-the-owners-projects-linux-windows-and-android-phones-what-waits-what-is-withdrawn.md)).

- The base of its owner's applications, and of the editor and games of SlimeEngine, which
  depends on uwui, never the reverse; and of the owner's desktop: its shell, Hollow, its login and
  lock screens, and what its compositor, Yuna, draws itself, on a Vulkan device that Yuna lends,
  a failure of uwui never taking Yuna down
  ([ADR-0266](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0266-uwui-targets-the-owners-shell-its-lock-and-login-screens-and-what-yuna-draws.md),
  reversing [ADR-0199](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0199-uwuis-targets-tools-and-references-narrowed.md)'s
  first decision).
- Embedded in a host that calls it: its core never owns the event loop, and runs without a window
  or a GPU.
- Drawn with its host's wgpu device: `uwui-render` takes the device, its queue, an encoder that
  the host submits and a target, and never sets a callback or a handler on a device that it is
  lent; SlimeEngine lends its own through a guarded door, since its milestone M6d.4b1b
  ([ADR-0244](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0244-the-engine-lends-its-device-through-a-guarded-door.md)).
  A host that opens its own device, as uwui's desktop host does since SlimeEngine's M6d.7a1,
  handles its loss: wgpu cannot be asked, and raises errors for what the host makes after the loss,
  which it ignores then.
- The same look on every platform; the behaviours that each platform's users expect. uwui ships one
  sober look, a start, and its components work with none; every other look is its program's
  ([ADR-0356](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0356-one-base-look-in-uwui-every-other-look-its-programs.md)).
- General needs alone: a component that one program asks, a terminal or a view of conversations, is
  built by that program on uwui's public contract
  ([ADR-0355](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0355-a-heavy-component-built-by-the-program-that-asks-it-on-uwuis-public-contract.md)).
- One code for Linux and Windows, no line written for one of them.
- Never aimed at one maker of GPUs, nor is any application on it: it asks the device what it can do
  ([ADR-0353](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0353-uwuis-1-0-for-the-owners-projects-linux-windows-and-android-phones-what-waits-what-is-withdrawn.md)). Really run on AMD's GPUs and on two drivers that draw on the CPU,
  lavapipe and WARP; NVIDIA's and Intel's untried.
- Read and driven by agents, through one core for agents and its MCP server; a user's own agents
  use a finished application through the actions that it declares once ([ADR-0213](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0213-uwuis-reach-its-lead-its-themes-and-agents.md), [ADR-0218](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0218-one-core-for-agents-in-uwui.md)).
- Paid for by its patrons, through GitHub Sponsors or Open Collective, from its public launch; no
  other paid offer ([ADR-0214](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0214-the-engine-under-a-licence-of-its-own-with-a-royalty.md)).
- Announced after its 1.0, then judged as a whole against GPUI with gpui-kit, Flutter and
  Jetpack Compose, SwiftUI, Electron and Tauri, Qt and Slint.

## 2. Quality bar

### References

- The most refined interfaces of the time: in motion, materials such as glass and shapes that
  morph, type, and responsiveness
  ([ADR-0170](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0170-applications-on-the-ui-framework.md),
  [ADR-0171](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0171-effects-of-the-interface.md)).
- Writing an application: no longer, and with no more concepts to learn, than with GPUI and
  gpui-kit, and better on what they lack: a change of the look, or of a game's screens, seen without
  compiling again, the start, memory, power at rest and in motion, Android, agents.
  Judged on whole programs, and on screens of reference chosen before the work and never tuned for.
- Games' interfaces, four families chosen by the owner on 2026-12-24: Persona 5 and Metaphor:
  ReFantazio, for menus of a strong identity in motion; Cyberpunk 2077 and GTA VI, for a HUD within the
  world; Baldur's Gate 3 and Civilization, for dense screens by mouse and by gamepad; Wuthering Waves,
  for menus of characters. None publishes what its interface costs a frame: they are judged by eye.
- Agents: they succeed with uwui at least as often as with the best rival, on fewer tokens
  ([ADR-0213](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0213-uwuis-reach-its-lead-its-themes-and-agents.md)).
- Measured as SlimeEngine is, the blind tests by people at the public launch: the light sensor,
  compiling's budgets and hours without a crash ([ADR-0215](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0215-the-engine-measured-against-the-market.md)).

### Screens of reference

Four screens, chosen with the owner on 2026-11-06 before any work on them, measure uwui
([ADR-0198](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0198-screens-of-reference-and-the-rivals-measured.md)).
They are never changed to suit a benchmark: a change is the owner's decision, in an ADR. Each has
two figures, in [`measurements.md`](measurements.md): the owner's program, the floor that a port
must not fall under; and its rivals, the bar to beat, the best of them criterion by criterion.

| Screen | What it is | Rivals |
|---|---|---|
| "Hello, World!" | gpui-kit's "Basic Example", word for word, from its README at [`b2aaa3e`](https://github.com/longbridge/gpui-kit/blob/b2aaa3e5f9a387dea74981586bfca33e7e08420d/README.md#basic-example): "Hello, World!" above a primary button, "Let's Go!", that prints "Clicked!" | The same with GPUI and gpui-kit, with GPUI alone, Flutter, Compose for the desktop, Electron, Tauri, Qt Quick, Slint, Iced and egui, each as its own documentation writes it ([`references/hello-world/`](../references/hello-world/README.md)) |
| Slatty's library | The grid of covers of Slatty, the owner's launcher, on the fake profile of 10,000 games that its `slatty-measure` makes; it scrolls 16 logical pixels a frame for 1,200 frames; a game's page opens, its key art fading in | Steam, on the owner's account; Nautilus and gThumb, on the same 10,000 covers |
| Opium's songs | The table of songs of Opium, the owner's music player, in its M3E theme, on a fake library of 8,500 local songs; it scrolls from end to end; a song plays, its wave of progress moving | Spotify and Cider, on the owner's accounts |
| Zed's file | Zed, scrolling a file of 100,000 lines made by [`scripts/long-file.py`](../scripts/long-file.py) | Zed itself: uwui has no editor of code before its 1.0 |

Every screen is measured on the same output: 3840 × 2160 at 240 Hz, at a scale of 1.5, its window
alone on it, in a headless sway, from outside, by [`scripts/measure.py`](../scripts/measure.py)
([ADR-0200](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0200-applications-measured-from-outside.md));
frames in motion are checked once on the owner's display. The rivals on the owner's accounts run on libraries of other sizes, written
beside their figures, and change with their versions: each figure names its version and its date.
The rivals were narrowed on 2026-11-06 to those that aim at what uwui aims at
([ADR-0201](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0201-the-rivals-narrowed.md)).

A fifth screen, rich in effects, joins them: glass over moving content, a background blurred, shapes
that morph, a transition on springs from one screen to the next. The owner chooses it before any work
on it, at Stage 2's start: that stage's pause menu, or Opium's screen of the song playing. Its rivals
are those that can draw it: Flutter, Compose, Electron, and SwiftUI on macOS. The gallery of the
market's mock-ups comes with the public launch.

#### The bar of each screen

The best rival on each criterion, measured on 2026-11-06, from
[`measurements.md`](measurements.md); memory is the proportional size of all a program's
processes, then its video memory. A program on uwui must beat each line, at the least; the floor,
the owner's program, is in `measurements.md` beside it. Its lead is a budget of its own, below.

"Hello, World!":

| Criterion | The bar | Held by |
|---|---|---|
| First frame shown / still | 71 / 71 ms | Slint |
| Memory | 39.8 / 98.2 MB | Slint; Compose's 19.1 MB of video memory set aside, its window smaller than the others' |
| At rest, under Wayland and Xwayland | 0 frames, 0 ticks, 0 wake-ups | Flutter, Qt Quick |
| What ships, all it needs within | 19.0 MB | Slint |

Slatty's library:

| Criterion | The bar | Held by |
|---|---|---|
| First frame shown / still | 286 / 911 ms | Nautilus |
| Memory, the grid open / scrolled / closed | 229.7 / 153.8; 404.0 / 149.9; 397.1 / 154.1 MB | gThumb |
| Memory, a game's page open | 1,547.0 / 406.3 MB | Steam, alone to have one |
| At rest | 0 frames, 0.0 % of a core, 1.2 wake-ups a second | Nautilus |
| Scrolled: frames a second, p99, longest | 242.1, 4.19 ms, 8.28 ms | gThumb |
| Scrolled: the processor | 169 % of a core at the display's rate; 50.4 % at 125 frames a second | gThumb; Steam |
| Scrolled: the GPU's power | 43.1 W | gThumb |

Opium's songs; Opium itself, the floor, is better than this bar on its start, its memory, its
rest, a song playing and its frames:

| Criterion | The bar | Held by |
|---|---|---|
| First frame shown / still | 448 / 4,409 ms | Spotify |
| Memory, the table open / a song played / scrolled / closed | 945.2 / 441.9; 886.3 / 367.4; 848.4 / 402.5; 888.1 / 499.8 MB | Cider; Spotify for video memory |
| At rest | 0 frames, 2.2 % of a core, 305 wake-ups a second | Spotify; Cider for wake-ups |
| A song playing: frames a second, the processor, the GPU's power | 4.6, 13.1 % of a core, 37.8 W | Cider |
| Scrolled: frames a second, p99 | 55.2, 24.9 ms | Spotify |
| Scrolled: the processor, the GPU's power | 21.2 % of a core, 37.9 W, at 55 frames a second | Spotify |

Zed's file, Zed itself:

| Criterion | The bar |
|---|---|
| First frame shown / still | 246 / 1,284 ms |
| Memory, the file open / scrolled / closed | 424.1 / 438.3 / 438.6 MB, 337.1 MB of video memory |
| At rest | 0 frames, 0.1 % of a core, 81.8 wake-ups a second |
| Scrolled: frames a second, p99, refreshes missed | 195.2, 8.27 ms, one frame in four |
| Scrolled: the processor, the GPU's power | 92.3 % of a core, 47.5 W |

### Machines

- The high tier: the class of an RX 6900 XT, 8 cores, 32 GB, the owner's machine until 2026-12-18; the
  present one, an RX 9070 XT and a Ryzen 7 7800X3D, checks a budget only once calibrated against it,
  when the owner says that it is at rest
  ([ADR-0335](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0335-budgets-kept-on-the-rx-6900-xt-checked-on-the-measuring-machine-through-ratios-measured-on-the-engines-own-benchmarks.md)); a display at 3840 × 2160 and 240 Hz:
  4.17 ms a frame. Frames follow the display, 60 to 240 a second and beyond.
- The desktop's lowest, at the 1.0: the owner's very modest laptop, not measured yet: an
  HP Laptop 17-ca2xxx, an AMD Athlon Silver 3050U (Zen, 2 cores at 1.4 to 3.2 GHz, 1 MiB of L2
  and 4 MiB of L3 cache) and its integrated Radeon (Vega) on amdgpu, 4 GiB of DDR4 on one module,
  a single channel at 2,400 MT/s, its second slot empty, 3.25 GiB of it left to programs; Ethernet,
  Wi-Fi and an ELAN touchpad; NixOS 26.11, Linux 7.1.5, the compositor niri. Its display's size and
  rate, its storage and its Vulkan driver are not yet known.
- Phones: an entry-level Android 14 phone, of the class of a Helio G99, 4 GB, a screen at 90 Hz,
  not measured; the owner's Pixel measures phones.
- The handheld tier: the owner's Steam Deck, 1280 × 800.
- After the 1.0: a computer without Vulkan nor Direct3D 12, drawn on the CPU; the web, on the laptop
  and the phone in a browser, the first load over Chrome's "slow 4G" profile.
- Televisions, after the 1.0: a Xiaomi TV Box S of the third generation (Amlogic, 2 GB, a Mali-G310, Google TV),
  the lowest box supported, not yet at hand; the owner's Apple TV 4K of 2022 (A15) for tvOS
  ([ADR-0233](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0233-uwuis-platforms-apples-chips-ios-and-the-tvs.md)).
- Apple's, after the 1.0: a Mac with Apple's chips checks macOS and builds for iOS and tvOS; none is at hand, and
  macOS's checks by hand are debt until one is ([ADR-0233](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0233-uwuis-platforms-apples-chips-ios-and-the-tvs.md)).

### Budgets

A budget missed is debt until it is met. No application runs on uwui yet; its desktop host's example and a blank window are measured since SlimeEngine's M6d.7a2c ([`measurements.md`](measurements.md#the-desktop-hosts-first-figures-2026-11-18)).

| Budget | Figure | Measured by |
|---|---|---|
| At rest | 0 frames and 0 own wake-ups a second; a caret that blinks stops after 10 s without input | every thread's context switches over 10 s, on each compositor of the series ([ADR-0185](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0185-rest-checked-in-ci.md), [ADR-0195](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0195-a-series-of-headless-compositors.md)) |
| A game's interface | a HUD, what it adds to the game's frame: 0.5 ms of GPU on each tier's own machine, 3840 × 2160 on the high tier and 1280 × 800 on the Steam Deck ([ADR-0245](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0245-the-interfaces-gpu-budget-counts-what-it-adds-to-the-frame.md)); a pause menu, a budget of its own, set at the end of Stage 1 from paths, a mask and a blur timed on both; no allocation at a frame once steady | the HUD and the menu of Stage 2, on a scene that stands for the game's |
| Input to present | at the 99th percentile, 1 frame, 4.17 ms on the high tier, at rest; in motion, the next image, a refresh of the display plus the frame's work; input to shown measured beside it ([ADR-0189](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0189-first-measures-of-time.md), [ADR-0309](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0309-input-to-shown-measured-beside-input-to-present-in-motion-an-input-reaches-the-next-image.md)) | a person's input given through the compositor, `input to present` in a trace; the desktop host by SlimeEngine's `scripts/host-cost.py` |
| Start | a typical application on the high tier, warm, to its first useful frame, 100 ms; cold, 500 ms ([ADR-0190](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0190-uwuis-requirements.md), [ADR-0192](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0192-the-budget-of-a-cold-start.md)) | the log's times, and the launch timed by `hyperfine` |
| Size and changes | a typical application on the high tier: at most 100 MB resident at rest, a binary of at most 20 MB, a change of its interface seen within 2 s ([ADR-0190](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0190-uwuis-requirements.md)) | the programs ported, Stages 3 to 6 |
| Power | each effect at rest and in motion, the GPU's and the CPU's, on the owner's machine and on a modest one ([ADR-0171](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0171-effects-of-the-interface.md)); its figure from the lead, below | decided with the effects |
| The lead | on each machine and screen, subtract from each program the cost of a *blank window* that only clears and presents: what is left of uwui's, its *own cost*, is at most a third of the best rival's: memory, the start, the processor, power, a frame's time and the package's size; at rest and from input to present, the blank window's figure ([ADR-0213](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0213-uwuis-reach-its-lead-its-themes-and-agents.md)). Where the rival's own cost is within the measures' noise, beating the line is the bar ([ADR-0353](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0353-uwuis-1-0-for-the-owners-projects-linux-windows-and-android-phones-what-waits-what-is-withdrawn.md)). Known debt: "Hello, World!"'s memory, where Slint's whole program takes 39.8 MB and uwui's blank window alone 32.4 | the blank window measured beside each screen, from SlimeEngine's M6d.7 |
| Porting | an application on uwui's APIs alone runs on Linux and Windows with no line written for one of them; on Android, a phone's screens and its package apart ([ADR-0353](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0353-uwuis-1-0-for-the-owners-projects-linux-windows-and-android-phones-what-waits-what-is-withdrawn.md)) | each program ported |
| Input to photon | timed by a light sensor on the screen, so that the rivals compare from outside ([ADR-0215](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0215-the-engine-measured-against-the-market.md)) | the light sensor's bench, from SlimeEngine's Stage 6e |
| Compiling | SlimeEngine's budgets of compiling, applied to an application on uwui; their figures for an application weighed at SlimeEngine's M6d.10b ([ADR-0215](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0215-the-engine-measured-against-the-market.md), [ADR-0220](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0220-the-roadmap-reshaped-by-the-market.md)) | at each milestone, on the high tier |
| Hours without a crash | at least 99.9 % of an application's hours of use without a crash, no work lost after one ([ADR-0215](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0215-the-engine-measured-against-the-market.md)) | the hours and crashes counted on the machine |
| Agents | at the public launch, an *agent bench*: a screen from a mock-up, a feature added, a bug fixed, a port to the web, given to the same agents in the same words with uwui and with GPUI and gpui-kit, Flutter, Compose, Electron, Tauri and Slint; at least the best rival's success, on fewer tokens; provisional ([ADR-0213](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0213-uwuis-reach-its-lead-its-themes-and-agents.md)) | success, tries, tokens and time, with the models, their versions and the date |

The interface's GPU time and a list's frame, which SlimeEngine's editor shares, stay in
[SlimeEngine's quality bar](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/ROADMAP.md#4-quality-bar)
until its milestone M6d.10a decides their home.

### Without a figure

- WCAG 2.2 at level AA, checked: screen readers on every platform, the whole application by the
  keyboard, contrasts checked in CI, touch targets of 48 dp at least.
- Reduced motion and reduced transparency; effects lightened on modest hardware and on battery.
- Every writing system, layouts mirrored for right-to-left.
- The same tests on a series of headless compositors, Weston, sway, KWin, Mutter and X11 through
  Xvfb, and on Windows by hand
  ([ADR-0195](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0195-a-series-of-headless-compositors.md)).
- Variable refresh rates, checked by hand: no headless compositor emulates them.
- macOS built and tested in CI on Apple's chips, its window alone at the 1.0: no key is read there, and
  the 1.0's documents say so ([ADR-0353](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0353-uwuis-1-0-for-the-owners-projects-linux-windows-and-android-phones-what-waits-what-is-withdrawn.md)). Its checks by hand, on a Mac with Apple's
  chips, never in a virtual machine, come with the rest of it
  ([ADR-0196](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0196-checks-by-hand-on-macos.md),
  [ADR-0233](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0233-uwuis-platforms-apples-chips-ios-and-the-tvs.md)).
- uwui's core built for the web in CI, so that nothing closes the way to it; the web itself after the
  1.0, through WebGPU alone.
- Colour: one way to blend, in sRGB's encoding, on every target; SDR white at 1.0, the display's
  headroom applied at the end; a colour description on every surface, image and plane; floats
  only while content asks; headroom and floats come with HDR images, after the 1.0 ([ADR-0234](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0234-uwuis-colour-model-before-its-api-is-stable.md)).
- Blind tests by people, at the public launch: an application's captures compared with its rivals' without knowing which
  is which ([ADR-0215](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0215-the-engine-measured-against-the-market.md)).
- No look imposed: each root names its look or names none, never by default
  ([ADR-0226](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0226-an-application-started-in-one-call-each-root-given-its-look.md),
  [ADR-0356](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0356-one-base-look-in-uwui-every-other-look-its-programs.md)).
- The base look's images of reference run in CI: a change that breaks one is refused.
- A user's agents: consent agent by agent, each action through the interface's own commands, undone
  and logged, no secret given ([ADR-0213](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0213-uwuis-reach-its-lead-its-themes-and-agents.md)).
- Content from outside read within limits of size, memory and time, fuzzed, and never crashing.
- No telemetry: uwui sends nothing over the network of its own accord.

## 3. Open decisions

| Topic | Candidates | Decided at |
|---|---|---|
| Games' interfaces on uwui's core with a layer of the engine's, or a framework of their own | the core, the direction that [SlimeEngine's ADR-0209](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0209-platforms-the-editor-and-agents.md) takes, confirmed by [the engine's measure](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/uwui-needs.md#the-measure-of-games-interfaces) | Stage 2's end |
| How vector shapes are drawn | by measurement: tessellated on the CPU, distance fields, or stencil then cover | Stage 1's end, timed on the Steam Deck |
| The fifth screen of reference | Stage 2's pause menu, or Opium's song playing | Stage 2's start |
| What the pause menu may cost | a budget apart from the HUD's: the game behind it is still | Stage 1's end |
| The components held by the freeze | the core alone is frozen; which components follow, and when, by their use | the 1.0 |
| iOS, tvOS and Android TV | with Aerith, once Apple's review accepts a minimal build of it ([ADR-0233](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0233-uwuis-platforms-apples-chips-ios-and-the-tvs.md)) | after the 1.0 |
| Glass over a plane that uwui cannot read on Apple's platforms | the system's glass as one step of the fallback, taken by the owner ([ADR-0235](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0235-content-from-outside-the-tree.md)) | after the 1.0, with the whole element |

## 4. Stages

### Now: uwui leaves SlimeEngine

SlimeEngine's Stage 6d: the figures before, how an application is written decided, uwui
decoupled from the engine, its desktop host on a series of compositors, one core for agents and
its MCP server, the actions declared once, then its code moved here. The core for agents,
`uwui-agent`, is a session without input or output, in JSON-RPC 2.0, its families each at its
version, which SlimeEngine's development channel carries since its M6d.9a1a
([ADR-0246](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0246-one-core-for-agents-cut-in-five-a-session-without-input-or-output.md)).
The host gives uwui its times since SlimeEngine's M6d.5b: `Instant` and `RootTime`, each
frame's time and its source, each event's, each root's clock, which a paused game holds with the
layers that open over its roots, the next frame due and the host's waker; the next wake comes
with the executor below
([ADR-0251](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0251-the-engines-host-clock-and-its-times.md)).
Since SlimeEngine's M6d.5c, the host gives uwui its input as events, each answered at once, and
reads each target's outputs: the clipboard is the host's, written through the outputs and read by
numbered requests answered as events, and the host asks what an input method asks, in the unit
that it counts in
([ADR-0253](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0253-input-as-the-hosts-events-each-targets-outputs-m6d5c-cut-in-three.md),
[ADR-0255](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0255-the-clipboard-through-the-outputs-and-the-hosts-questions.md)).
Since its M6d.5c3a, each root draws on its target, a layer on its root's, and each target keeps its
own pointer, focus, modal roots, layers and outputs; the active target, that of the last key or
button, serves what names no element. A modal root blocks its own target alone: one that blocks a
parent window or every window waits for a dialog in a window of its own, or panels torn off into
windows
([ADR-0256](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0256-each-root-on-its-target-each-target-its-input-the-active-target-m6d5c3-cut-in-two.md)).
Since its M6d.5c3b, each target draws its own frames at its own time, which its motions read, and
asks for a frame when it holds a change to draw
([ADR-0258](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0258-each-target-its-frame-and-its-time-a-change-asks-for-its-targets-frame.md)).
Since its M6d.5d1, each reader of what the interface means, a screen reader's window and, from
M6d.9a2c, the agents' requests that wait for a change, follows its own changes, on its own
target's tree; no number guards a
screen reader's late request, since no platform tells which tree it was asked on
([ADR-0261](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0261-each-reader-of-meaning-its-changes-each-target-its-tree-no-number-on-a-screen-readers-action-m6d5d-cut-in-two.md)).
Since its M6d.5d2, the translation into AccessKit's tree is uwui's, in `uwui-accesskit`, MIT OR
Apache-2.0: any host gives each window's tree to its own adapter through one `ScreenReaderTree`,
and makes the window's node only when an update holds it
([ADR-0262](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0262-uwui-accesskits-api-one-tree-per-window-the-hosts-node-made-when-needed.md)).
Since its M6d.9a1b3a, the interface's family is uwui's: its messages live in `uwui-agent`, each
element naming its target, and `uwui` answers them behind its feature `agents`, which a build for
shipping leaves out; an agent reads where the code that wrote an element's own style is
([ADR-0259](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0259-the-interfaces-family-in-uwui-agent-answered-by-uwui-an-elements-style-by-its-own-request.md)).
Since its M6d.9a1b3b1, an agent reads a long list by pages: a cursor to the rest, bound to the
process and to the interface that made it, each page bounded by a count, by bytes within the line
that the tool reads and by a share of the frame's time, its long texts cut; `uwui-agent` holds
the page and its cursor, and `uwui` walks its tree by pages, each element resumed where it stands
now
([ADR-0260](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0260-a-long-list-read-by-pages-a-cursor-bound-to-its-maker-pages-bounded-by-time-m6d9a1b3b-cut-in-two.md),
[ADR-0263](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0263-the-cursor-of-elements-anchored-on-its-next-sibling-what-a-list-may-skip-the-slots-read.md)).
Since its M6d.9a1b3b2, a long text is read by pages too, the engine's editor's journal: the page of
`uwui-agent` gives the bytes of JSON of one character, which its cut counts, and a page's clock
read between the pieces of a text
([ADR-0265](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0265-the-editors-journal-read-by-pages-its-number-drawn-by-the-journal-pages-of-whole-entries-on-the-editors-thread.md),
[ADR-0267](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0267-a-page-of-the-journal-apart-from-the-one-handler-a-cut-journals-start-refused-a-floor-of-4-kib.md)).
Since its M6d.5e1, the host gives uwui the window's focus, which makes its target the active one
and, as it leaves, ends a drag and Alt pressed alone; the size of text and less motion come
through one door, a host's from the system and a program's from its user, the user's first; a
covered window, a suspend and low memory are the host's alone until a part of uwui reads them
([ADR-0264](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0264-the-lifecycle-before-each-targets-size-a-lost-surface-made-again-within-a-budget-m6d5e-cut-in-two.md)).
Since its M6d.5e2, the host gives each target its image's size in pixels and its scale, which every
root on it fills, a layer lying within it, the interface reading its boxes at the scale they were
laid out at until the next frame; a root over another takes the pointer where it acts, a press,
the wheel or a drop, and lets it through elsewhere: a game's HUD over its pause menu needs no
setting
([ADR-0268](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0268-each-target-its-size-from-its-host-a-root-fills-it-stacked-roots-take-where-they-act.md)).
Since its M6d.9a2a, uwui's MCP library, `uwui-mcp`, MIT OR Apache-2.0, gives the interface's
family as tools to any MCP server: it reaches a program through the carrier that its server's type
is, SlimeEngine's development channel until `uwui dev`'s, with which uwui's MCP server as a program
comes; a call that its agent cancels cancels its request; a program's faults reach the agent as
tools' errors; it keeps nothing for an agent between calls, as MCP `2026-07-28` has no session. An
agent follows what changes through requests that wait, from M6d.9a2c, since agents' clients show a
model only a tool's results
([ADR-0269](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0269-uwuis-mcp-library-reaches-a-program-through-its-host-faults-as-tool-errors-changes-followed-by-requests-that-wait-m6d9a2-cut-in-three.md),
[ADR-0272](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0272-the-carriers-families-and-its-connections-state-join-it-at-their-first-reader.md)).
Since its M6d.9a2b1, a server on `uwui-mcp` gathers its tools by families, each with its paragraph
of the server's instructions, a tool's name taken twice an error when it is built, and asks any
family's request in that family's own types; the core's welcome gives, for each family refused, the
version that the program serves, so that a tool names the side to build again
([ADR-0274](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0274-the-engines-families-typed-on-the-cores-way-a-family-not-served-refused-as-it-is-sent-m6d9a2b-cut-in-two.md),
[ADR-0275](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0275-a-familys-refusal-gives-the-version-that-the-program-serves.md)).
Since its M6d.7a1, uwui's desktop host, `uwui-desktop`, MIT OR Apache-2.0, runs an application on
uwui alone, `run(look, window, app)`, on a windowing layer of its own: Wayland's yet, spoken through
`wayland-client`, its frames on the compositor's frame callback and none at rest, its time on the
grid of the callbacks, the pointer's events at their own times anchored on the host's clock, its own
device; its example rests in Weston, sway, KWin and Mutter. The keyboard, the cursor, the fractional
scale and frames drawn just in time come at M6d.7a2, then X11, Windows and macOS
([ADR-0270](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0270-uwuis-desktop-host-on-a-windowing-layer-of-its-own-cut-by-platform-m6d7-cut-in-six.md),
[ADR-0271](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0271-frames-on-the-platforms-signal-drawn-just-in-time-none-at-rest.md))
([SlimeEngine's plan](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/PLAN.md)).

### The stages to the 1.0

Decided on 2026-12-24 ([ADR-0354](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0354-uwuis-stages-to-its-1-0-each-ended-by-a-program-the-core-alone-frozen.md)). A stage ends when a program runs on it. Sizes
are estimates in milestones, a program's own port apart; Stage 6d did 94 in 48 days, several sessions
at once.

| Stage | It ends when | Size |
|---|---|---|
| Before: the end of SlimeEngine's Stage 6d | uwui's code is here; the contract with Yuna is written, [ADR-0359](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0359-the-contract-between-uwui-and-yuna-the-gpu-lent-the-images-and-the-failures.md); the owner's machine is calibrated | planned there, and 2 |
| 1. Writing an application | the engine's editor runs whole on it | 16 |
| Then: uwui hosted by Yuna | a real interface shows in Yuna | 3 |
| 2. A game's interface | a HUD and a pause menu by gamepad alone, within their budgets; the owner judges the menu | 29 |
| Then: two trials, thrown away | their reports | 4 |
| 3. Slatty | it runs on uwui on Linux and Windows, at least as well as today | 12 |
| 4. Pluto on the desktop, begun beside 3 | it holds no egui, at least as good as today | 10 |
| 5. Pluto on Android phones | at least as good as its Kotlin application | 12 |
| 6. Opium on the desktop, then the 1.0 | it runs on uwui, and no program asked a break of the core for four weeks | 8 |

At each stage's end SlimeEngine moves its editor, its games and its examples to it. The three costliest
things to change after the freeze come first: the element's contract, the boundary between the tree and
the renderer, and styles.

### Stage 1: writing an application

**Goal.** A person or an agent writes an application, and a component of its own, more easily than with
GPUI and gpui-kit, in Rust. Its milestones are cut on E1's figures, at SlimeEngine's M6d.10b.

- The element's contract that E1 designs: a widget that a program writes can do all that uwui's own can;
  uwui's own widgets moved onto it. An item's state follows its key; a change draws again only what it touches.
  The contract leaves room to keep the display list across frames, which E1's figures say whether to build.
- An application started in one call, `uwui::run`, under an attribute that writes each platform's entry,
  from the one crate that an application names, its *facade*; the engine and libraries of components
  name the core. Each root given its target and its look, replaced while it runs with its state kept;
  the application's themes, sheets and parts stacked over it
  ([ADR-0226](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0226-an-application-started-in-one-call-each-root-given-its-look.md)).
- State that changes the interface through signals, and the frame's values through live values,
  cells that any thread writes and an element reads as it is drawn
  ([ADR-0205](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0205-signals-change-uwuis-interface.md),
  chosen from [the four models measured](measurements.md#three-models-beside-the-control-on-m6d1bs-bench-2026-11-07)):
  a list fed by its changes by key, signals fed by a state outside uwui in batches, and a timer
  that wakes only when what it shows changes, once a second for seconds.
- The interface's tasks on an executor of uwui's own, each owned by the scope that started it and
  cancelled with it, its timers on their root's clock, whose next deadline the host waits for and
  meets at a wake that runs tasks and draws nothing, a task woken outside a frame too, so that a
  hidden window's timers end
  ([ADR-0227](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0227-the-time-that-motion-reads.md)): no thread of uwui's for them. Other threads change signals through a channel that a task of the
  view receives, a burst taken whole in the next frame; a channel made outside the view outlives
  a reload
  ([ADR-0211](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0211-the-executor-and-other-threads-through-channels.md),
  [measured](measurements.md#the-interfaces-executor-and-other-threads-2026-11-07)). The adapter
  for tokio apart.
- Rust's code reloaded while the application runs: a function's body through `subsecond`, its
  patches compiled and sent by `dx` and applied by the host between two frames, `uwui dev`
  compiling with line tables alone
  ([ADR-0212](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0212-a-functions-body-reloaded-through-subsecond-and-dx.md),
  [measured](measurements.md#a-functions-body-reloaded-through-subsecond-2026-11-07), beside
  [the rivals' reloads](measurements.md#the-rivals-reloads-2026-11-07)); a type's state through
  signals named by their authors, kept through `serde`
  ([ADR-0210](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0210-signals-named-for-a-reload.md),
  [measured](measurements.md#signals-named-across-a-reload-2026-11-07)). Measured here on Windows and
  within the engine's own host too, where it was not tried.
- A library of components in layers: behaviour, state, focus and meaning in uwui's components, the look
  apart. A component is drawn by a tree of named parts, built in Rust, which a program or a game
  replaces from its own crate; states reach the parts through rules, values that move as shares read
  when drawn, content through slots
  ([ADR-0222](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0222-what-a-theme-is.md), [ADR-0357](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0357-screens-written-in-rust-in-files-for-games-interfaces-from-uwuis-second-stage.md));
  rules typed for each part
  ([ADR-0229](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0229-styles-typed-as-declarations.md)). A test kit renders each component in
  each state, density and direction, at 200 % text too.
- One virtual list for every use: rows of any height, one axis or two, keyed, its selection a model that
  reaches rows not built, its scroll anchored; grids and trees on it.
- Styles written in code: an element's own style, typed, with its states, naming the themes'
  values by tokens; over the rules' bases, under their states and the user's size of text;
  density and contrast reaching them by the themes' names alone, a number written in code staying
  the author's
  ([ADR-0223](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0223-styles-written-in-code-through-tokens.md),
  [ADR-0237](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0237-the-users-text-size-and-less-motion-density-and-contrast-by-names.md)).
  Built in the engine before the move: the declarations that code writes, with their states, in
  the mask order, a rule's state over a base written in code, a hover or a press that never
  changes the box, the place of each call kept
  ([ADR-0231](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0231-an-elements-own-style-written-in-code.md));
  transitions that move every colour that a style holds, from the derive's list, elements that
  move alike sharing the style shown, the frame after a change of theme and each frame of its
  transition within targets of allocations
  ([ADR-0232](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0232-transitions-read-the-derives-colours-and-share-what-they-show.md));
  the user's size of text, a curve of stops, over every text but icons and a list's rows, given
  with less motion as the user's preferences, the frame after its change within a target of
  allocations ([ADR-0237](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0237-the-users-text-size-and-less-motion-density-and-contrast-by-names.md));
  tokens, the themes' values named in code by four kinds, a colour, a length, a duration and a
  number, each crate's list declared to the interface, which reads each token in its kind when it
  takes its themes, the core's roles among them
  ([ADR-0238](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0238-tokens-typed-named-in-code-declared-by-each-crate.md)). Built here: the look's own tokens, its spacings, radii, sizes of text,
  durations and colours, declared by the look as a value; under forced colours, which leaves of a
  rule named a role, recorded as the sheets are read; less transparency through a set of values
  by their names, as contrast; a style's reload through `uwui dev` timed again, a token that it
  adds read at the next taking of the themes ([ADR-0238](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0238-tokens-typed-named-in-code-declared-by-each-crate.md)). A token and less motion read when a component, a knob or a meter, is drawn, with live values, a component their first reader, so that a change of theme or of the preferences draws again without running a view ([ADR-0242](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0242-the-canvas-moved-in-three-steps-tokens-read-when-drawn-later.md)). A theme's or a style sheet's file changed is sent by `uwui dev` over its one connection,
  which relays `dx`'s patches, after an interval of 50 ms and a few milliseconds of the program's ([ADR-0224](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0224-a-files-change-reaches-the-application-through-the-development-tool.md),
  [measured](measurements.md#a-style-sheets-change-seen-2026-11-09)). One macro, `files!`, names an
  application's files and embeds them in every build
  ([ADR-0226](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0226-an-application-started-in-one-call-each-root-given-its-look.md)).
- Values that move declared in style sheets, so that a transition is tuned without compiling.
- Every document of uwui in KDL, a theme's values and rules, shortcuts, docks' layouts and games'
  screens, read by uwui's own reader, which SlimeEngine's Stage 6d built: without recursion, its size, depth and count of items bounded,
  checked against KDL's official tests, its errors at their line and column; a theme's values in
  groups of their kinds; a table of shortcuts a node for each scope, `scope global { Primary+Z
  edit.undo }`, its chords naming `Primary`, Ctrl or ⌘ after the platform, a value, and shown as
  the platform writes them, `Ctrl+Shift+Z` or `⇧⌘Z`; a dock's layout `version 1` first, then the
  default that it was made from, then its tree, read leniently within its version, a later version
  left as it is and a breaking one written under another name, its numbers read back to the same
  `f32`; the cooked form a document's text
  ([ADR-0241](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0241-every-document-of-uwui-in-kdl-read-by-its-own-reader.md)).
- The base look, light, dark and of high contrast, in three densities, compact, comfortable and couch; a
  root may name none, and its components then draw only what its program gives them
  ([ADR-0356](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0356-one-base-look-in-uwui-every-other-look-its-programs.md)). The system's preferences followed, light or dark, contrast and
  forced colours, less motion and transparency, the size of text and saving power, read by a crate of
  uwui's that the engine's platform layer calls too; the user's own choice over the system's. Under
  forced colours, the colours that code writes give way by property, with an opt-out for content that
  the elements below inherit; the roles that they add beside the seven that the components' defaults
  read ([ADR-0230](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0230-the-cores-roles-and-each-kinds-defaults.md),
  [ADR-0237](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0237-the-users-text-size-and-less-motion-density-and-contrast-by-names.md)).
  How a game shows the focus its own way, the core's ring kept wherever nothing else does.
- Each pointer named and followed, hover, press and capture kept for each; touch, gestures, inertia, the
  long press; double clicks, the pointer's shapes, smooth and sideways scrolling
  ([ADR-0285](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0285-every-pointer-named-in-the-hosts-events-the-tree-following-each-with-touch.md)).
- Text as a message or a literal, a locale and a fake language of test
  ([ADR-0284](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0284-uwuis-text-a-message-or-a-literal-from-its-authoring-api-fluent-later.md)).
- The colour model's types alone, so that a wide display breaks no API later: a description on every
  surface and image, one way to blend, in sRGB's encoding, on every target; the rest of it after the 1.0
  ([ADR-0234](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0234-uwuis-colour-model-before-its-api-is-stable.md)).
- A kind registered by its name and an element reached by its own, for screens in files and for agents;
  a surface that declares its actions; a short reference for the agents that write the ports.
- Fuzzing under guidance of coverage in CI, of the reader of KDL first.
- Paths, a mask and a blur timed on the high tier and on the Steam Deck: Stage 2's budgets are set from
  these figures. The path of WebGL2 and OpenGL ES removed first.

**Exit.** "Hello, World!" and Slatty's library, written on it, take no more lines nor concepts than with
GPUI and gpui-kit, counted as [the ideal code](ideal-code/README.md) is; SlimeEngine's editor and dev overlay hold no panel on the old way; one value of the inspector
changed draws one element again, the items sent to the GPU within the number that E1 writes; Stage 2's
budgets are written.

**Then, uwui hosted by Yuna:** drawn on the Vulkan device that Yuna lends, by the contract of
[ADR-0359](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0359-the-contract-between-uwui-and-yuna-the-gpu-lent-the-images-and-the-failures.md);
Yuna owns the loop, the images, the clock and the focus, uwui never waits, says when it next wants a
frame, draws with fewer effects when asked, and a fault of its own leaves Yuna running. Live windows
inside an interface come later, with Yuna's overview. Exit: the choice of what to share, Yuna's first interface, shown in Yuna on a
list of windows made for the test.

### Stage 2: a game's interface

**Goal.** Menus and HUDs as strong as the four families of reference, at a cost that the game does not
feel, by gamepad alone. On a scene that stands for the game's, in this repository, which lends its
device and its pass, so that uwui waits for no game.

**First half, drawing and motion:**

- Drawing in the host's pass, at every frame; what lies behind read from the host's image.
- Transforms, of a group as of one letter; masks of any shape, animated; paths, and vector shapes that
  morph; blend modes; several shadows, gradients of several stops and radial ones, dithered; an outline
  and a gradient on text.
- Groups drawn apart into images of their own, kept while they do not change; what lies behind an
  element blurred, bent, tinted and lit: glass, a material of uwui's. The canvas draws them in passes,
  keeps its items across frames and writes what changed
  ([ADR-0243](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0243-the-canvas-reads-its-items-by-index-from-a-buffer-or-a-texture.md)). Its
  prototype's glass, four panels, kept 0.5 ms at 3840 × 2160 on what it adds to the frame; at 1280 ×
  800, its passes' boundaries alone went past the share of the RX 6900 XT that stands for the Steam
  Deck, 50 µs, so that it is timed on the Deck itself
  ([ADR-0245](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0245-the-interfaces-gpu-budget-counts-what-it-adds-to-the-frame.md),
  [measured](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/measurements.md#m6d4a-the-canvass-prototype)).
- The fifth screen of reference.
- Motion: transforms animated, curves and springs, delays in cascade, animations driven by
  scrolling and by gestures, interrupted without a jump, an element that becomes another, variable
  fonts whose axes move; a rate capped for each animation, effects stopped while the window has
  lost the focus, nothing drawn at rest.
- A motion's target named for good, and its time set from outside: SlimeEngine's timeline without code
  comes on it, at its Stage 9b.
- The time that motion reads ([ADR-0227](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0227-the-time-that-motion-reads.md)): each window's frame read at when it shows, given,
  predicted, asked, ready under a variable refresh, on the display's grid or simulated, never back; motion placed by its formula,
  no cap after a late frame; one clock of the host's that counts a suspend, and two types,
  `Instant` and `RootTime`; each root's time and speed, the application's motion and timers
  following it, hover, press, focus and uwui's own timings on the host's clock, a layer on the clock of the root that it opens over, a pause menu a root of its own; input's events in the
  host's clock, a fling starting at its input, a transition at its first frame; a motion asking for
  a frame when its drawing changes visibly, under a cap of one frame in n refreshes, halved for
  lasting motion while saving power; `now`, `shown_at` and `next_frame` in place of a signal of the
  frame's time; the civil time, its zone and offset, through the timer at a granularity.
- Text styled by ranges, revealed letter by letter after it is shaped, measured whole before.
- Images read from files, decoded away from the interface's thread, in a cache bounded by memory that
  frees the GPU's; cropped to cover, cross-faded, textures updated at each frame; an element that shows
  a 3D image of the game's.
- A switch for each effect, by tier and by the player, from the start.

**Second half, in the hands:**

- Gamepads, an input of the core as the keyboard is: plugged and unplugged, several at once, their dead
  zones and their repeat.
- Focus by direction: groups that let it leave, loop it or stop it, a neighbour named where geometry is
  wrong, the last child remembered, a list or a slider entered and left, where it goes when its element
  does. One focus for each player, each with their gamepad.
- Layers that say what they consumed, so that a click on a menu never fires; Back closes one.
- Hints that follow the device in use, without flicker; the game draws its buttons' images.
- Several roots in one frame, each with its clock, its scale and its safe area, for a shared screen; a
  smallest size of text for each form of screen, 9 px at 1280 × 800 on the Steam Deck, 12 advised.
- A press held to confirm; events for the game's sounds and vibrations: the focus moved, an action
  taken or refused.
- A root's tree of meaning read without a window, for menus spoken aloud.
- Games' screens in files, reloaded as they are saved ([ADR-0357](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0357-screens-written-in-rust-in-files-for-games-interfaces-from-uwuis-second-stage.md)), in KDL 2.0:
  a screen's elements, their names, classes and literal texts,
  the commands that a press runs and slots that code fills, no expression and no style; a named
  element bound by the view's code through methods that a macro generates, the compiler checking
  its names; a name keying its element, so that its state and its kept signals stay when an element
  comes before it; a kind of component from another crate named by its prefix and registered by
  that crate. A layout's change
  sent by `uwui dev`, the view's function not run again
  ([ADR-0225](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0225-layouts-written-in-kdl-reached-from-code-by-their-names.md),
  [measured](measurements.md#a-layouts-change-seen-2026-11-09)).

Subtitles, buttons' images, names over characters and interfaces within the world stay the engine's
layer.

**Exit.** By gamepad alone, on the high tier at 3840 × 2160 and 240 Hz and on the Steam Deck: a HUD
within 0.5 ms of GPU, a pause menu written in files within its own budget, two players each with their
menu; the interface's share of the main thread that Stage 1's end set; no allocation at a frame once
steady; the power of each effect measured, at rest and in motion; the owner judges the menu beside the references. Games'
interfaces on uwui's core are then confirmed, or not; an inventory and a dialogue come later, held to the
same criteria.

**Then, two trials thrown away,** each with its report: a plane of video under glass, on Linux
([ADR-0236](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0236-one-trial-of-content-from-outside-for-aerith-and-magnolia.md)); uwui on the
owner's Pixel, in an Android view that a Kotlin activity holds.

### Stage 3: Slatty

**Goal.** The owner's launcher, by mouse and from a couch.

- Shelves that scroll sideways, drawers, the dialogs that are missing; an inventory of 500 items by
  gamepad, on the same grid as its covers.
- A keyboard on screen driven by a gamepad; a radial menu.
- Translation through Fluent; every writing system, layouts mirrored for right-to-left.
- The system: notifications with an image, the tray, choosing files, one instance, a window blurred over
  the desktop, an adapter for tokio; each a crate apart from the core.
- A secret's memory cleared after use and kept out of dumps, before the freeze.

**Exit.** Slatty on uwui in place of today's, on Linux and Windows, at least as good on each figure of its
screen of reference.

### Stage 4: Pluto on the desktop

**Goal.** The owner's daily tool. Begun beside Stage 3; the heavy components are Pluto's own
([ADR-0355](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0355-a-heavy-component-built-by-the-program-that-asks-it-on-uwuis-public-contract.md)).

- Text selected and found across a long list's rows, built or not; text with elements within its lines,
  a dialogue of a game's among its uses; a grid of glyphs drawn fast; popups anchored to a range of
  text; the same view shown twice.
- An image from outside that takes the pointer, the keyboard and an input method, and gives its own
  tree of meaning.
- A sidebar, tabs, stacked screens; forms; settings, and a window's state kept; dragging between
  programs, links, a start with the session.
- A view that pans and zooms, for graphs and trees of skills; one simple chart.

**Exit.** Pluto's native client holds no egui, and is at least as good as today on each figure measured
before its port; a conversation of 5,000 messages scrolls within the
display's rate at the 99th percentile.

### Stage 5: Pluto on Android phones

**Goal.** One interface's code for the desktop and the phone, a phone's screens apart.

- The host, an Android view, which Opium's Kotlin application can hold too; the surface lost and made
  again; the system's keyboard; Back, predicted; TalkBack; one pane or two; notifications.
- Fonts given as bytes and loaded when a text first needs them, with a fallback for each writing system.
- The physics of scrolling, the handles of a selection and the vibrations that Android's users expect.

**Exit.** Pluto's Android application on uwui, on the Pixel, at least as good as its Kotlin one on its
start, its frames, its memory and its power.

### Stage 6: Opium, then the 1.0

**Goal.** The music player on the desktop, its own Material 3 Expressive look built in Opium; then the
core frozen.

- Tables of 100,000 rows, a header that stays, columns moved and sorted; shapes that morph; the user's
  own agents, through the actions that a finished program declares.
- SlimeEngine's first game HUD, on the engine's layer; Stage 2's scene stands for it if no game has one
  yet.
- The API read against five programs, and against what Magnolia and Aerith will ask; WCAG 2.2 at level AA
  checked; the audit.

**Exit.** Opium's desktop runs on uwui at least as well as today; no program asked a break of the core for
four weeks after that; the core, the crate `uwui`, then keeps semantic versioning: elements and their contract,
state, tasks, text, styles, focus and input, motion, roots and clocks, meaning. The renderer, the hosts
and the components keep versions of their own.

### After the 1.0

- **The public launch:** publication on crates.io, a site, a book, small finished applications; `uwui
  new`, `run`, `bundle` and `doctor`, `bundle` delegating to the tools that make each package, which each
  program makes itself until then; the gallery, the
  same application written with each rival, the agent bench; outside contributions and patronage opened.
- **Hollow:** surfaces of the layer shell and of the session's lock, their popups, an input method's
  client, a calendar, suggestions
  ([ADR-0266](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0266-uwui-targets-the-owners-shell-its-lock-and-login-screens-and-what-yuna-draws.md)).
- **macOS's rest:** the keyboard, a window's life, the bar, the clipboard, input methods and VoiceOver,
  the menu bar, packages signed.
- **The web:** its trial, then its host, through WebGPU alone; dictionaries of words loaded apart, which
  take 1.93 MB of the core's 2.35 MB compressed
  ([measured](measurements.md#the-package-for-the-web-measured-again-2026-11-11)); a budget of 1 MB,
  provisional.
- **With Aerith:** Android TV, iOS, tvOS, each with its trial; media keys and the system's player.
- The element for content from outside the tree: a plane by default, composed by uwui while an
  effect needs its frames, in step with the interface where the platform allows it, input, focus
  and accessibility forwarded, a budget of live planes, its API experimental until Aerith or
  Magnolia ships on it; frames decoded by the GPU shown without a copy, the player staying the
  application's ([ADR-0235](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0235-content-from-outside-the-tree.md)). HDR images, gain maps applied at the live headroom, and the rest of the colour model: floats only while
  content asks, wide gamuts in themes and images ([ADR-0234](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0234-uwuis-colour-model-before-its-api-is-stable.md)).
- **For the engine:** a component's parts in files before its Stage 8; a file written back by a tool,
  its order and comments kept, before its Stage 11; a timeline without code, with its Stage 9b.
- Opium on the phone, whose prototype waits for its desktop; whole Android applications without Kotlin.
- The renderer on the CPU; extensions in WebAssembly; the live inspector; updates of an application, at
  most an optional crate.

Withdrawn, back if a project of the owner's asks: AVIF, JPEG XL, HEIC, Lottie, spelling, a stylus's
pressure, the map, global shortcuts, one service of files and the network for every platform
([ADR-0353](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0353-uwuis-1-0-for-the-owners-projects-linux-windows-and-android-phones-what-waits-what-is-withdrawn.md)).
