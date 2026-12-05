# Roadmap

[← Project IDC](../README.md)

✅ done · 🟨 partly done · ⬜ not started

## Done

- ✅ Tuned kernel that boots and passes runtime checks
- ✅ Latency benchmark; keep only what helps
- ✅ `idc` app: game mode and profiles
- ✅ BORE verified on 7.3.7 and made the default
- ✅ Arch package that layers the IDC settings on Arch's `linux` config (built and boot-tested in QEMU; real-PC boot pending)
- ✅ Fallback kernel always in the boot menu, with a rollback guide
- ✅ `idc agent` stage 1: folder sandbox, review and live undo, seccomp, PID namespace, idle CPU, presets
- ✅ Proton brain: per-class slices and CPU shares, learned per-game tuning from frame times (experimental)

## A. Make it installable

- ⬜ NVIDIA open modules via DKMS, built in CI on every kernel bump
- ⬜ Secure Boot: signing guide or signed builds
- ⬜ Prebuilt pacman repo built by GitHub Actions

## B. Prove it

- ⬜ Baselines against Arch `linux`, `linux-zen`, `linux-cachyos`, XanMod
- ⬜ Bare-metal frame times (1% and 0.1% lows, MangoHud) in 5 to 10 games
- ⬜ Realistic background load: Steam download, Discord share, browser video, shader compile
- ⬜ Re-run per release and publish a results page

## C. Fix what players complain about

- 🟨 Shader stutter (partly: larger cache sizes set by `idc run`, compile threads steered below the game)
- ⬜ `idc sched`: sched_ext switching (scx_lavd), benchmarked against slices
- ⬜ AMD X3D: game threads on the V-Cache CCD
- ⬜ Intel hybrid: game threads on P-cores
- 🟨 Detect ananicy-cpp and GameMode conflicts (partly: `idc proton doctor` warns)
- ⬜ Hybrid-GPU laptops: automatic dGPU offload
- ⬜ Game mode undoes itself on exit
- ⬜ Anti-cheat warning before launch (honest: no kernel fixes it)

## D. Regular-user experience

- ⬜ GUI or tray app for profiles, game mode and agents
- 🟨 `idc doctor` (partly: `idc proton doctor`)
- ⬜ `idc steam enable`: add the launch option to every Steam game
- ⬜ Install and uninstall guide for non-experts

## E. AI

- ⬜ `idc agent` stage 2: network allow-list, denial log
- ⬜ Local LLM performance: huge pages, GPU and VRAM checks, memory caps
- ⬜ Opt-in community results ("ProtonDB for tuning")

## F. Project health

- ⬜ Publish the source code under GPL-2.0 for the kernel parts
- ⬜ CI: build and `make test` on every push
- ⬜ Real commit history and a CHANGELOG
