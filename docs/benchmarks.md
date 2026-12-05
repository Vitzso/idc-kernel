<p><a href="../README.md"><b>Project IDC</b></a> &nbsp;/&nbsp; <a href="kernel.md">Kernel</a> &nbsp;·&nbsp; <a href="idc-app.md">idc app</a> &nbsp;·&nbsp; <a href="proton-brain.md">Proton brain</a> &nbsp;·&nbsp; <a href="agent.md">Agent sandbox</a> &nbsp;·&nbsp; <b>Benchmarks</b> &nbsp;·&nbsp; <a href="install.md">Install</a> &nbsp;·&nbsp; <a href="roadmap.md">Roadmap</a></p>

# Benchmarks

## What is measured

`make bench` boots the kernel in QEMU (KVM) with a small Rust program as PID 1. It runs a normal-priority thread that sleeps 1 ms in a loop, like a game polling input, while one CPU hog per CPU keeps the machine fully busy, and records how late each wake-up is (5,000 samples per scenario). Lower is better. **p99**, the worst 1%, is what you feel as stutter and input lag.

| Scenario | Load | What it models |
|---|---|---|
| same-group | Hog threads inside the "game" process | Worst case: the game competing with its own threads |
| background | Hogs in a separate session (`setsid`) | A download, compile or launcher running alongside |
| game-slice | Background, and the game thread asks for a 100 µs slice | What `idc run` does |

Setup: Linux 7.3.7, Arch on WSL2, 16-core host, VM with 2 vCPUs and KVM. Median of 5 runs, microseconds.

## Scheduler shootout (2026-12-04)

![Scheduler shootout chart](../assets/chart-shootout.svg)

"idc (EEVDF)" is the previous default: upstream EEVDF with autogroup and lazy preemption.

| Scenario | stock p99 | idc (EEVDF) p99 | BORE p99 | PDS p99 |
|---|---:|---:|---:|---:|
| same-group | 413 | 421 | **93** | **93** |
| background | 422 | 154 | **97** | **95** |
| game-slice | 96 | 97 | 109 | 95 |

| Scenario | stock max | idc max | BORE max | PDS max |
|---|---:|---:|---:|---:|
| same-group | 1080 | 996 | **680** | 4143 |
| background | 991 | 914 | 2138 | 3242 |
| game-slice | 1321 | 1484 | 1106 | 3793 |

- **BORE** cuts worst-1% lag 4.5x against the previous IDC default (4.4x against stock) when the load is inside the game, which no setting fixed before, and improves the background case too. Trade-off: the single worst wake-up with background load rose to about 2 ms (from about 0.9 ms), and game-slice p99 is 12 µs higher than the previous default.
- **PDS** (Project C) matches BORE's p99, but every run had 3 to 4 ms worst-case spikes in every scenario, which are felt as stutter. It also removes sched_ext and autogroup.

**Decision:** BORE is the IDC default. PDS and plain EEVDF stay available as variants so `make bench` keeps comparing against them.

## Preemption and autogroup (2026-12-04)

![Preemption and autogroup chart](../assets/chart-preemption.svg)

| Scenario | stock p99 | idc (full) p99 | idc-lazy p99 |
|---|---:|---:|---:|
| same-group | 413 | 439 | 414 |
| background | 417 | 367 | **128** |
| game-slice | 95 | 97 | 95 |

p50 was 65 to 70 µs everywhere. Max values ranged from about 140 to 3,200 µs from run to run and are too noisy to compare.

What changed because of it:

1. **Lazy preemption became the default.** Full preemption was slightly worse in every scenario. `preempt=full` still works at boot.
2. **Autogroup stays on.** Background load in another session costs the game 3.3x less worst-case lateness (417 → 128 µs).
3. **Short slices belong in user space.** A 100 µs slice request cuts p99 to about 95 µs even on stock (any kernel since 6.12), so `idc run` applies it to game threads.

> [!NOTE]
> These numbers come from a VM. They show the relative effect of each setting; absolute values on bare metal will differ. Bare-metal frame-time tests in real games, against the kernels players actually use, are on the [roadmap](roadmap.md).

---

<p align="center"><sub><a href="../README.md">Project IDC</a> · <a href="https://vitzso.github.io/idc-kernel/">live page</a></sub></p>
