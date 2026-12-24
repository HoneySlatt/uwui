<p align="center">
  <img src="logo/uwui.svg" alt="uwui's logo: a blue drop with eyes and a smile, above the name uwui" width="192">
</p>

# uwui

uwui is a UI framework in Rust, drawn by the GPU, for Linux, Windows and Android phones at its 1.0;
macOS whole, the web, televisions, iOS and tvOS come after it. It is embedded in a host that calls it, runs
without a window or a GPU when tested, looks the same on every platform, and is read and driven by
agents. It is the base of the interfaces of
[SlimeEngine](https://github.com/HoneySlatt/SlimeEngine), its editor and games, and of applications.

## State

- uwui is in development and not usable yet. Nothing is announced; the version 0.0.0 on crates.io
  only keeps its name.
- Its code still lives in SlimeEngine, in `crates/uwui` and `crates/uwui-render`. SlimeEngine's
  Stage 6d moves it here, with its history.
- Its 1.0 is for its owner's own projects. It is announced after, and outside contributions open
  then; until then, issues and pull requests from others are not taken. A vulnerability is reported privately, as [`SECURITY.md`](SECURITY.md) says.

## Where to read next

- [`docs/ROADMAP.md`](docs/ROADMAP.md): what uwui is, its quality bar, its open decisions and its
  stages.
- [`docs/PLAN.md`](docs/PLAN.md): the work in progress.
- [`docs/measurements.md`](docs/measurements.md): what the programs of uwui's pilots and their
  rivals measured, on its screens of reference.
- [`docs/survey-writing-an-application.md`](docs/survey-writing-an-application.md): what other
  frameworks do on how an application is written, read for the decisions still open.
- [`docs/ideal-code/`](docs/ideal-code/README.md): each screen of reference as an author would want
  to write it, in each of the four state models compared.
- [`scripts/`](scripts): the tools that measure any application from outside, without a probe in
  its code; [`scripts/measure.py`](scripts/measure.py) first.
- [`references/hello-world/`](references/hello-world/README.md): the screen "Hello, World!" in ten
  frameworks, frozen.
- [`docs/adr/README.md`](docs/adr/README.md): where its decisions are recorded.

## Checks

```sh
nix develop -c scripts/check.sh
```

It checks the links between the Markdown files, with lychee, the scripts' syntax, the
arithmetic of `scripts/measure.py` and what `scripts/count_code.py` counts, by their tests.

## Licence

uwui is under the MIT licence or the Apache licence 2.0, at your choice:
[`LICENSE-MIT`](LICENSE-MIT), [`LICENSE-APACHE`](LICENSE-APACHE). Its logo is not under them: its
author keeps its rights, and [`logo/README.md`](logo/README.md) says how it may be shown.
