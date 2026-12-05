<p><a href="../README.md"><b>Project IDC</b></a> &nbsp;/&nbsp; <b>Kernel</b> &nbsp;·&nbsp; <a href="idc-app.md">idc app</a> &nbsp;·&nbsp; <a href="proton-brain.md">Proton brain</a> &nbsp;·&nbsp; <a href="agent.md">Agent sandbox</a> &nbsp;·&nbsp; <a href="benchmarks.md">Benchmarks</a> &nbsp;·&nbsp; <a href="install.md">Install</a> &nbsp;·&nbsp; <a href="roadmap.md">Roadmap</a></p>

# The IDC kernel

The IDC kernel is **upstream Linux stable 7.3.7** plus the **BORE scheduler** patch and a handful of small, benchmarked settings. The installable package starts from Arch's own `linux` config, so real-hardware drivers are all there, and layers the IDC settings on top.

## What it changes

| Area | Setting | Why it helps games |
|---|---|---|
| Latency | BORE scheduler (benchmarked winner) | Game and input threads get the CPU first: 4.4x lower worst-case lag than stock with load inside the game |
| Latency | Autogroup | Background downloads or compiles get their own CPU share: 3.3x lower worst-case lag with background load |
| Latency | Lazy preemption (upstream default, benchmarked best) | Switchable at boot with `preempt=full` |
| Latency | 1000 Hz timer | The scheduler reacts every 1 ms instead of 4 ms |
| Gaming | NTSYNC | Faster Windows games under Proton and Wine |
| Gaming | sched_ext | Lets you plug in gaming CPU schedulers, many written in Rust |
| Input | uinput, xpad, PlayStation, Nintendo, Steam drivers | Controllers work out of the box, with rumble |
| Memory | MGLRU, THP on request, zram | Fewer stutters when RAM is tight |
| Network | BBR + fq | Steadier ping online |

## One small file per area

Every setting lives in a config fragment. A script merges them into the kernel config, and a second script fails the build if any requested option was dropped along the way.

| Fragment | Content |
|---|---|
| `10-latency` | BORE on, lazy preemption, dynamic preemption, 1000 Hz, autogroup |
| `20-gaming` | NTSYNC, sched_ext with BPF/BTF, in-kernel config |
| `30-input` | uinput, xpad, PlayStation, Nintendo, Steam drivers, rumble |
| `40-memory` | MGLRU, THP on request, zram |
| `50-network` | BBR + fq |
| `60-agent` | What `idc agent` needs: Landlock, seccomp, namespaces (user, PID, IPC, network), overlayfs, audit, no TIOCSTI |
| `90-qemu-test` | Only what the test VM needs |

## Why BORE

BORE ([firelzrd/bore-scheduler](https://github.com/firelzrd/bore-scheduler), also CachyOS's default) won a scheduler shootout against upstream EEVDF and PDS. It is the only one that fixed lag caused by load **inside** the game's own process, and it kept sched_ext and autogroup. The BORE patch is pinned by commit and checksum. Plain EEVDF and PDS stay available as variants so every benchmark keeps comparing against them. Numbers: [benchmarks.md](benchmarks.md).

## Checked where it runs

`make test` builds the kernel, boots it in QEMU with a small Rust program (`idc-init`) as PID 1, and checks every setting inside the running kernel. The test passes only when the VM reports `IDC-BOOT-OK`, which includes checking that `idc run` hands its short slice to the game and that `idc profile` applies.

---

<p align="center"><sub><a href="../README.md">Project IDC</a> · <a href="https://vitzso.github.io/idc-kernel/">live page</a></sub></p>
