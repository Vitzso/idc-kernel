# Project IDC

**A measured gaming kernel and a smart game launcher for any Arch Linux install, with a safe place to run AI agents.**

[Live page](https://vitzso.github.io/idc-kernel/) · [How it works](#how-it-works) · [Results](#results) · [Docs](#docs) · [Limits](#limits-plainly)

![The IDC page: an interactive terminal showing the bench command](assets/screenshot-bench.png)

The project page is a small terminal. Type `help`, or tap a command. You can link straight to a section too:
[#idc](https://vitzso.github.io/idc-kernel/#idc) ·
[#proton](https://vitzso.github.io/idc-kernel/#proton) ·
[#agent](https://vitzso.github.io/idc-kernel/#agent) ·
[#install](https://vitzso.github.io/idc-kernel/#install) ·
[#limits](https://vitzso.github.io/idc-kernel/#limits)

---

## What Project IDC is

Three parts that work together:

| Part | What it is | Who it's for |
|---|---|---|
| **IDC kernel** | Upstream Linux stable (7.3.7) plus the BORE scheduler and small, benchmarked gaming settings | Arch players who want lower lag without switching distro |
| **`idc` app** | A Rust command-line app: game mode, profiles, status, the Proton brain and an AI agent sandbox | Anyone on Arch, also on the `linux`, `linux-zen` or CachyOS kernels |
| **Benchmarks** | Reproducible latency tests that decide which settings stay | Players choosing a kernel, and the project deciding what to keep |

It is a kernel and an app for Arch Linux, **not a full distribution**.

### Principles

1. **Measured, not claimed.** A setting stays only if a benchmark shows it helps. Results are published with their caveats.
2. **Checked where it runs.** `make test` boots the kernel and confirms every setting is live, not just written in a config file.
3. **No root, no daemon, where possible.** `idc run` and `idc agent` work as the normal user.
4. **Never break a game.** Every game-mode step is best-effort. A missing feature prints a warning and the game still starts.
5. **Honest limits.** The docs say what is not covered: anti-cheat, VM-only numbers, sandbox limits.

---

## How it works

![Architecture: You and Steam call the idc app, which talks to the IDC kernel; make test and make bench check both in QEMU](assets/architecture.svg)

- **You or Steam** start a game with `idc run %command%`, or use `idc` in a terminal.
- **The `idc` app** puts the game in its own session (so autogroup shields it from background work) and asks the scheduler for 100 µs time slices. For Proton games it also steers threads and tunes live. See [docs/idc-app.md](docs/idc-app.md).
- **The IDC kernel** is upstream Linux with BORE and six small config fragments: latency, gaming, input, memory, network and the agent sandbox. See [docs/kernel.md](docs/kernel.md).
- **`make test` and `make bench`** boot the kernel in QEMU with a tiny Rust PID 1 that checks every setting live and measures wake-up latency.

### Play: one launch option

In Steam, right-click a game → Properties → Launch Options:

```
idc run %command%
```

That's all a player needs. `idc run` starts the game in game mode and, for Proton games, runs the Proton brain beside it.

![The idc section of the page on a phone](assets/screenshot-phone.png)

### The Proton brain

![Proton brain loop: detect, sort threads by job, steer, measure frame times, test one change, repeat](assets/proton-brain.svg)

When `idc run` sees a Proton launch, it stays beside the game. It sorts the game's threads by job (render, present, audio, shader compile, Wine helpers) and gives each job its own CPU slice and CPU share, so shader compiling cannot crowd out the render thread. It then tests one change at a time against MangoHud frame times and keeps only what helps, per game. Experimental. See [docs/proton-brain.md](docs/proton-brain.md).

![The proton section of the page](assets/screenshot-proton.png)

### AI helpers

`idc agent` runs an AI coding agent (Claude Code, Codex CLI, ollama, or any terminal program) so it can only change the folders you give it. You review its changes before you keep them, or undo them in live mode. The kernel enforces the limits with Landlock, seccomp and namespaces. While a game runs, the agent only gets idle CPU time. See [docs/agent.md](docs/agent.md).

```sh
cd ~/Projects/x
idc agent run claude-code ~/Projects/x   # Claude Code, limited to this folder
idc agent diff                           # what it changed
idc agent accept                         # keep the changes (or: idc agent discard)
```

---

## Results

Every number below comes from `make bench`: a thread that sleeps 1 ms in a loop, like a game polling input, while one CPU hog per CPU keeps the machine busy. The chart shows how late its wake-ups are at the worst 1% (p99), which is what you feel as stutter and input lag.

![Scheduler shootout: BORE cuts p99 from 413 to 93 µs with load inside the game and from 422 to 97 µs with background load](assets/chart-shootout.svg)

- **BORE** cuts the worst-1% lag **4.4x** against stock when the load is inside the game itself (413 → 93 µs), which no setting fixed before, and 4.4x with background load (422 → 97 µs). It became the IDC default.
- Its trade-off: the single worst wake-up with background load rose to about 2 ms (from about 0.9 ms), and with 100 µs game slices p99 is 13 µs higher than stock.
- **PDS** matched BORE's p99 but had 3 to 4 ms spikes in every run, and it removes sched_ext and autogroup, so it stays a variant only.

![Preemption and autogroup: lazy preemption with autogroup cut background p99 from 417 to 128 µs](assets/chart-preemption.svg)

Before BORE, the same benchmark decided two other settings: **lazy preemption** (full preemption was worse in every scenario) and **autogroup** (background load in another session cost the game 3.3x less worst-case lateness, 417 → 128 µs).

> **Caveat.** These numbers come from a KVM virtual machine with 2 vCPUs (median of 5 runs, Linux 7.3.7). They show each setting's relative effect; absolute values on real hardware will differ. Bare-metal frame-time tests are on the roadmap.

Full tables: [docs/benchmarks.md](docs/benchmarks.md).

---

## Install

![The install section of the page](assets/screenshot-install.png)

The IDC kernel installs **next to** Arch's stock `linux` package, so the stock kernel stays in the boot menu as a fallback. Steps, NVIDIA notes and rollback: [docs/install.md](docs/install.md).

> **Source code is not public yet.** This repository holds the project page, the docs and the results. The install steps need the source repository, which is still private.

---

## Docs

| Page | What's in it |
|---|---|
| [docs/kernel.md](docs/kernel.md) | Every kernel setting, by area, and why it's there |
| [docs/idc-app.md](docs/idc-app.md) | `idc run`, profiles, status, every command |
| [docs/proton-brain.md](docs/proton-brain.md) | How the Proton brain steers and tunes, switches, MangoHud details |
| [docs/agent.md](docs/agent.md) | The AI agent sandbox: what it can reach, review and live mode, what it does **not** protect |
| [docs/benchmarks.md](docs/benchmarks.md) | Method, scenarios, all result tables |
| [docs/install.md](docs/install.md) | Build, install, boot entry, fallback, rollback |
| [docs/roadmap.md](docs/roadmap.md) | What's done and what comes next |

---

## Limits, plainly

- No kernel setting fixes kernel-level anti-cheat.
- The benchmark numbers come from a virtual machine.
- The Arch package has been built and boot-tested in QEMU; booting on a real PC is not confirmed yet.
- The Proton brain has not been tested on real Steam games yet, only with a fake Proton game in the VM check.
- The AI sandbox shrinks what an agent can reach. It cannot make escape impossible, and with the default network setting an agent can still send anything it is allowed to read.

---

<sub>Project IDC · Linux 7.3.7 + BORE · Rust tools · for Arch Linux</sub>
