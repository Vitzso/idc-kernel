<p align="center">
  <a href="https://vitzso.github.io/idc-kernel/"><img src="assets/banner.svg" alt="Project IDC: a measured gaming kernel and game launcher for Arch Linux. Worst-1% wake-up lag with load inside the game: stock 413 µs, IDC 93 µs, 4.4x lower." width="100%"></a>
</p>

<p align="center">
  <img alt="Linux 7.3.7" src="https://img.shields.io/badge/linux-7.3.7-4fc1c6?style=flat-square&labelColor=111418">
  <img alt="Scheduler: BORE" src="https://img.shields.io/badge/scheduler-BORE-4fc1c6?style=flat-square&labelColor=111418">
  <img alt="For Arch Linux" src="https://img.shields.io/badge/for-Arch%20Linux-2b3038?style=flat-square&labelColor=111418">
  <img alt="Tools in Rust" src="https://img.shields.io/badge/tools-Rust-2b3038?style=flat-square&labelColor=111418">
  <img alt="Status: experimental" src="https://img.shields.io/badge/status-experimental-e8452c?style=flat-square&labelColor=111418">
</p>

<p align="center">
  <a href="https://vitzso.github.io/idc-kernel/"><b>Open the live page</b></a>
  &nbsp;·&nbsp; <a href="#how-it-works">How it works</a>
  &nbsp;·&nbsp; <a href="#results">Results</a>
  &nbsp;·&nbsp; <a href="#install">Install</a>
  &nbsp;·&nbsp; <a href="#docs">Docs</a>
  &nbsp;·&nbsp; <a href="#limits-plainly">Limits</a>
</p>

<br>

<p align="center">
  <img src="assets/at-a-glance.svg" alt="At a glance: 4.4x lower worst-1% lag with load inside the game (BORE), 3.3x lower with background load (autogroup), 100 µs CPU slices for game threads from one Steam launch option." width="100%">
</p>

## What Project IDC is

A gaming-tuned Linux kernel for Arch, plus `idc`, a small Rust command-line app that starts and tunes your games. The goal: **low input lag, smooth frame times and zero setup.** Every setting stays only if a benchmark shows it helps.

| | Part | What it is |
|:--|:--|:--|
| **1** | **IDC kernel** | Upstream Linux stable 7.3.7, the BORE scheduler and six small, benchmarked config fragments |
| **2** | **`idc` app** | Game mode, profiles, status, the Proton brain and an AI agent sandbox. Also works on `linux`, `linux-zen` and CachyOS kernels |
| **3** | **Benchmarks** | Reproducible latency tests that decide which settings stay |

> [!NOTE]
> It is a kernel and an app for Arch Linux, **not a full distribution**.

## See it

<p align="center"><a href="https://vitzso.github.io/idc-kernel/"><img src="assets/screenshot-bench.png" alt="The live page on desktop: a terminal that ran the bench command and drew stock vs IDC wake-up lag as block bars" width="100%"></a></p>

The [live page](https://vitzso.github.io/idc-kernel/) is a small terminal. Type `help`, or tap a command. It works on phones too, and you can jump straight to a section: [#idc](https://vitzso.github.io/idc-kernel/#idc) · [#proton](https://vitzso.github.io/idc-kernel/#proton) · [#agent](https://vitzso.github.io/idc-kernel/#agent) · [#install](https://vitzso.github.io/idc-kernel/#install) · [#limits](https://vitzso.github.io/idc-kernel/#limits)

## How it works

<p align="center"><img src="assets/architecture.svg" alt="Architecture: You and Steam call the idc app, which talks to the IDC kernel through setsid, sched_setattr, cgroups, Landlock and seccomp; make test and make bench check both in QEMU." width="100%"></p>

<img src="assets/screenshot-phone.png" align="right" width="240" alt="The live page on a phone, showing the idc command list">

**Play with one launch option.** In Steam, right-click a game → Properties → Launch Options:

```
idc run %command%
```

`idc run` starts the game in its own session, so autogroup shields it from background work, and asks the scheduler for 100 µs CPU slices that every game thread inherits. No root, no daemon. More: [docs/idc-app.md](docs/idc-app.md) · [docs/kernel.md](docs/kernel.md)

### Proton brain

<p align="center"><img src="assets/proton-brain.svg" alt="Proton brain loop: detect the Proton launch, sort threads by job, steer with per-job slices and CPU shares, measure MangoHud frame times, test one change and keep it only if better, then repeat." width="100%"></p>

For Proton games, `idc run` stays beside the game. It sorts threads by job (render, present, audio, shader compile, Wine helpers) so shader compiling cannot crowd out the render thread, then tests one change at a time against MangoHud frame times and keeps only what helps, saved per game. **Experimental.** More: [docs/proton-brain.md](docs/proton-brain.md)

### AI helpers

`idc agent` runs an AI coding agent (Claude Code, Codex CLI, ollama or any terminal program) so it can only change the folders you give it. You review its changes before you keep them, or undo them in live mode. The kernel enforces the limits with Landlock, seccomp and namespaces, and the agent only gets idle CPU time while you play.

```sh
cd ~/Projects/x
idc agent run claude-code ~/Projects/x   # Claude Code, limited to this folder
idc agent diff                           # what it changed
idc agent accept                         # keep it (or: idc agent discard)
```

More, including what it does **not** protect: [docs/agent.md](docs/agent.md)

## Results

`make bench` runs a thread that sleeps 1 ms in a loop, like a game polling input, while one CPU hog per CPU keeps the machine busy, and measures how late it wakes up. The worst 1% (p99) is what you feel as stutter and input lag.

<p align="center"><img src="assets/chart-shootout.svg" alt="Scheduler shootout, p99 in microseconds. Same-group: stock 413, idc EEVDF 421, BORE 93, PDS 93. Background: stock 422, EEVDF 154, BORE 97, PDS 95. Game-slice: stock 96, EEVDF 97, BORE 109, PDS 95." width="100%"></p>

- **BORE** cuts worst-1% lag **4.4x** against stock with load inside the game (413 → 93 µs) and with background load (422 → 97 µs). It is the IDC default.
- **Trade-off:** the single worst wake-up with background load rose to about 2 ms (from about 0.9 ms), and with 100 µs game slices p99 is 13 µs higher than stock.
- **PDS** matched BORE's p99 but had 3 to 4 ms spikes in every run and removes sched_ext and autogroup, so it stays a variant.

<details>
<summary><b>Before BORE: preemption and autogroup</b></summary>
<br>
<p align="center"><img src="assets/chart-preemption.svg" alt="Preemption and autogroup, p99 in microseconds. Background: stock 417, full preemption 367, lazy preemption with autogroup 128." width="100%"></p>

The same benchmark kept **lazy preemption** (full was worse in every scenario) and **autogroup** (background load in another session cost the game 3.3x less worst-case lateness, 417 → 128 µs).
</details>

> [!NOTE]
> These numbers come from a KVM virtual machine with 2 vCPUs (median of 5 runs, Linux 7.3.7). They show each setting's relative effect; absolute values on real hardware will differ. Full tables: [docs/benchmarks.md](docs/benchmarks.md)

## Install

The IDC kernel installs **next to** Arch's stock `linux` package, so the stock kernel stays in the boot menu as a fallback.

```sh
make package
sudo pacman -U packaging/linux-idc/linux-idc-*.pkg.tar.zst
cargo install --path tools/idc-tune     # the idc app
```

Signing keys, NVIDIA, boot entries and rollback: [docs/install.md](docs/install.md)

> [!IMPORTANT]
> **The source code is not public yet.** This repository holds the project page, the docs and the results; the install steps need the source repository, which is still private.

## Docs

| | |
|:--|:--|
| [**Kernel**](docs/kernel.md) | Every kernel setting by area, and why it's there |
| [**`idc` app**](docs/idc-app.md) | `idc run`, profiles, status, every command |
| [**Proton brain**](docs/proton-brain.md) | How it steers and tunes, off switches, MangoHud |
| [**AI agent sandbox**](docs/agent.md) | What an agent can reach, review and live mode, what it does not protect |
| [**Benchmarks**](docs/benchmarks.md) | Method, scenarios, every result table |
| [**Install**](docs/install.md) | Build, install, boot entry, fallback, rollback |
| [**Roadmap**](docs/roadmap.md) | What's done and what comes next |

## Limits, plainly

> [!WARNING]
> - No kernel setting fixes kernel-level anti-cheat.
> - The benchmark numbers come from a virtual machine.
> - The Arch package is built and boot-tested in QEMU; booting on a real PC is not confirmed yet.
> - The Proton brain has not been tested on real Steam games yet, only with a fake Proton game in the VM check.
> - The AI sandbox shrinks what an agent can reach. It cannot make escape impossible, and with the default network setting an agent can still send anything it is allowed to read.

<br>

<p align="center"><sub>Project IDC · Linux 7.3.7 + BORE · Rust tools · for Arch Linux</sub></p>
