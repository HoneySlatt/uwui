# Plan

What is being worked on now. Direction beyond it: [`ROADMAP.md`](ROADMAP.md).

## Current

- uwui is leaving SlimeEngine: SlimeEngine's Stage 6d, milestones M6d.0 to M6d.12, planned and
  followed in [SlimeEngine's plan](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/PLAN.md)
  ([ADR-0194](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0194-stage-6d-uwui-leaving-the-engine.md)).
- This repository was made public on 2026-11-06, unannounced, with its direction and its quality
  bar
  ([ADR-0197](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0197-uwuis-repository-public-from-now.md)).
- SlimeEngine's M6d.1, how an application is written, left here its
  [survey](survey-writing-an-application.md), [each screen's ideal code](ideal-code/README.md) and its
  prototypes' figures in [`measurements.md`](measurements.md)
  ([ADR-0202](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0202-how-m6d1-compares-ways-of-writing-an-application.md)).
- The stages to the 1.0 were designed again with the owner on 2026-12-24: [the
  roadmap](ROADMAP.md#4-stages), [ADR-0353](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0353-uwuis-1-0-for-the-owners-projects-linux-windows-and-android-phones-what-waits-what-is-withdrawn.md)
  to [ADR-0357](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0357-screens-written-in-rust-in-files-for-games-interfaces-from-uwuis-second-stage.md).
- SlimeEngine's E1, the element's contract, designed before M6d.10a on a prototype thrown away,
  writes here too: what the rivals do on a program's own widgets, an item's state kept by its key
  and drawing again only what changed, in the [survey](survey-writing-an-application.md); its
  prototype's figures in [`measurements.md`](measurements.md)
  ([ADR-0294](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0294-the-elements-contract-designed-by-e1-before-m6d10-on-a-prototype-thrown-away.md)).
- Then here: what the move needs decided at SlimeEngine's M6d.10a, its crates' names and CI among
  them; then its code, at M6d.11, which keeps the logo already in `logo/` rather than the copy in
  SlimeEngine's `crates/uwui/logo`; then this repository's Stage 1 cut into milestones here, in this file,
  at M6d.10b on E1's figures, before SlimeEngine's audit of Stage 6d
  ([ADR-0300](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0300-m6d10-cut-in-two-what-the-move-needs-before-it-uwuis-first-stage-planned-after.md)).

## Beside it, before Stage 1

Each in a session of its own.

| What | Done when | Waits for |
|---|---|---|
| **Y0. The contract with Yuna, on paper.** Who gives the Vulkan device, its one queue and its lock, the images, their format and their semaphore, the clock, the input, the focus and the tree of meaning; what each does when the other fails ([uwui#3](https://github.com/HoneySlatt/uwui/issues/3)). The cases of one test of conformance that both repositories will run. Its code comes after Stage 1 | the owner has validated the ADR, which lists the test's cases | nothing; before Yuna's M2.11 |
| **N1. The new machine calibrated,** then Slatty, "Hello, World!" and their rivals measured again on it, their sections added to [`measurements.md`](measurements.md) ([ADR-0335](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/adr/0335-budgets-kept-on-the-rx-6900-xt-checked-on-the-measuring-machine-through-ratios-measured-on-the-engines-own-benchmarks.md)) | each budget has its ratio, each bar its new line | the owner, who gave the go and says when the machine is at rest |

## Written down for later

- The editor's look, named Pro until now, is reworked with the owner, from mock-ups, as the editor's
  panels move onto Stage 1: SlimeEngine's
  [Stage 6c](https://github.com/HoneySlatt/SlimeEngine/blob/main/docs/stage-6c.md) holds it.
- Slatty's, Opium's and Pluto's own plans follow the new order.
