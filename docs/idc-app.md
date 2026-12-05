<p><a href="../README.md"><b>Project IDC</b></a> &nbsp;/&nbsp; <a href="kernel.md">Kernel</a> &nbsp;·&nbsp; <b>idc app</b> &nbsp;·&nbsp; <a href="proton-brain.md">Proton brain</a> &nbsp;·&nbsp; <a href="agent.md">Agent sandbox</a> &nbsp;·&nbsp; <a href="benchmarks.md">Benchmarks</a> &nbsp;·&nbsp; <a href="install.md">Install</a> &nbsp;·&nbsp; <a href="roadmap.md">Roadmap</a></p>

# The `idc` app

`idc` is a small Rust command-line app for players. It is not part of the kernel package, and it also works on other kernels (`linux`, `linux-zen`, CachyOS). It installs with `cargo install --path tools/idc-tune` and lands in `~/.cargo/bin`. No root needed except for profiles.

![The idc section of the page on a phone](../assets/screenshot-phone.png)

## Game mode: `idc run`

```sh
idc run <game> [args...]
```

Game mode starts the game in its own session, so **autogroup** keeps background work from crowding it out, and asks the scheduler for **100 µs time slices**, which every game thread inherits. In the benchmark this cut worst-case wake-up lag to about 95 µs. Every step is best-effort: if something is missing, `idc` prints a warning and the game still starts.

**Steam:** right-click a game → Properties → Launch Options:

```
idc run %command%
```

For Proton games, `idc run` also runs the [Proton brain](proton-brain.md).

## Profiles

```sh
sudo idc profile competitive   # or: balanced, battery
idc profiles                   # what each profile changes
```

Profiles set the CPU governor and energy preference, and keep autogroup and huge-pages-on-request on. Settings a machine doesn't support are skipped and reported, never forced.

## Status

```sh
idc status   # current gaming-related settings
```

## Every command

| Command | What it does |
|---|---|
| `idc run <game> [args...]` | Start a game in game mode: own session, short CPU slices |
| `idc profile <name>` | Apply a profile: competitive, balanced or battery (needs root) |
| `idc profiles` | List the profiles and what each one changes |
| `idc status` | Show the current gaming-related settings |
| `idc proton doctor` | System checks for Proton gaming, with fixes |
| `idc proton games` | Games seen, learned settings, experiment progress |
| `idc proton report [APPID]` | Last session: build, env, ntsync, threads, stutter causes, experiments |
| `idc proton set APPID VAR=VAL` | Add a per-game environment variable |
| `idc proton unset APPID VAR` | Remove one |
| `idc proton reset APPID` | Forget what was learned for a game |
| `idc agent ...` | Run AI agents in a sandbox with review and undo: see [agent.md](agent.md) |

## Planned

`idc doctor` (drivers, Vulkan, swap, conflicts, with plain-English fixes), `idc sched` (switch sched_ext schedulers) and `idc steam enable` (add the launch option to every Steam game). See the [roadmap](roadmap.md).

---

<p align="center"><sub><a href="../README.md">Project IDC</a> · <a href="https://vitzso.github.io/idc-kernel/">live page</a></sub></p>
