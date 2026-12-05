<p><a href="../README.md"><b>Project IDC</b></a> &nbsp;/&nbsp; <a href="kernel.md">Kernel</a> &nbsp;·&nbsp; <a href="idc-app.md">idc app</a> &nbsp;·&nbsp; <b>Proton brain</b> &nbsp;·&nbsp; <a href="agent.md">Agent sandbox</a> &nbsp;·&nbsp; <a href="benchmarks.md">Benchmarks</a> &nbsp;·&nbsp; <a href="install.md">Install</a> &nbsp;·&nbsp; <a href="roadmap.md">Roadmap</a></p>

# The Proton brain

> [!NOTE]
> **Experimental.** When `idc run` sees a Proton launch, it does more than game mode.

![Proton brain loop](../assets/proton-brain.svg)

## What it does

1. **Detect.** It recognises a Proton launch from the command Steam passes in.
2. **Sort.** It stays beside the game and sorts the game's threads by job: render, present, audio, shader compile, Wine helpers.
3. **Steer.** Each job gets its own CPU slice and, when the system allows it, its own CPU share. The aim: shader compiling cannot crowd out the render thread.
4. **Measure.** MangoHud writes a frame-time log.
5. **Test.** `idc` compares the current settings against one change at a time (for example a lower CPU weight for compile threads). A change is kept only when the frame times show it helps.

What it learns is saved per game, by Steam app ID, in `~/.local/share/idc/proton/<appid>/`, and used again on the next launch.

It also sets shader cache size variables (Nvidia or Mesa) and, for GE-Proton 10-9, `PROTON_USE_NTSYNC=1`. Variables you already set are left alone.

![The proton section of the page](../assets/screenshot-proton.png)

## Use it

The same launch option as any game:

```
idc run %command%
```

## Off switches

Put them in the launch options before `idc run`, for example `IDC_PROTON_TUNE=off idc run %command%`.

| Variable | Effect |
|---|---|
| `IDC_PROTON=off` | No Proton handling. Plain game mode, as for any game. |
| `IDC_PROTON_TUNE=off` | Steer threads, but do not run experiments. |

## Commands

```sh
idc proton doctor             # system checks for Proton gaming, with fixes
idc proton games              # games seen, learned settings, experiment progress
idc proton report [APPID]     # last session: build, env, ntsync, threads, stutter causes, experiments
idc proton set APPID VAR=VAL  # add a per-game environment variable
idc proton unset APPID VAR    # remove it
idc proton reset APPID        # forget what was learned for a game
```

## MangoHud

- MangoHud must be installed for learning. Without it, `idc run` still steers threads with the saved settings, and the session report notes "not tuning: MangoHud not found".
- Your own MangoHud setup stays as you set it; `idc` only adds the frame-log keys. If any of your MangoHud config files, or your `MANGOHUD_CONFIG`, names an `output_folder`, `idc run` does not tune that game and leaves MangoHud alone. Steering still runs.
- Without your own setup, the overlay is hidden on MangoHud 0.8.5 or newer; with an older or unknown version a small FPS counter shows.

## Limits, plainly

- Not tested on real Steam games yet. It is tested with a fake Proton game in a VM check that boots the real kernel and confirms the tuner reaches a verdict.
- Results are only as good as the frame-time noise. A game with uneven frame times needs more play before a change shows as better, and some changes end as "no difference".
- Per-job CPU shares need cgroup v2 with the `cpu` controller delegated to your user through a systemd user session. Without it, games still run and are steered with slices only; `idc proton doctor` warns.
- If no frames arrive from MangoHud, nothing is learned that session; the game still runs and is steered.

---

<p align="center"><sub><a href="../README.md">Project IDC</a> · <a href="https://vitzso.github.io/idc-kernel/">live page</a></sub></p>
