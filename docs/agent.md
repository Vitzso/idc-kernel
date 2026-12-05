<p><a href="../README.md"><b>Project IDC</b></a> &nbsp;/&nbsp; <a href="kernel.md">Kernel</a> &nbsp;·&nbsp; <a href="idc-app.md">idc app</a> &nbsp;·&nbsp; <a href="proton-brain.md">Proton brain</a> &nbsp;·&nbsp; <b>Agent sandbox</b> &nbsp;·&nbsp; <a href="benchmarks.md">Benchmarks</a> &nbsp;·&nbsp; <a href="install.md">Install</a> &nbsp;·&nbsp; <a href="roadmap.md">Roadmap</a></p>

# AI helpers: `idc agent`

`idc agent` runs an AI agent (Claude Code, Codex CLI, ollama, or any terminal program) so that it can only change the folders you give it, and you can review what it changed before you keep it, or undo it in live mode. The limits are enforced by the kernel: Landlock file rules, a system-call filter and private namespaces. No root, no background service. It works best on the IDC kernel, which has every protection it needs switched on; on another kernel, `idc agent check` says what is missing.

```sh
cd ~/Projects/x
idc agent run claude-code ~/Projects/x   # Claude Code, limited to this folder
idc agent diff                           # what it changed
idc agent accept                         # keep the changes
idc agent discard                        # or throw them away
```

## What the agent can reach

| | |
|---|---|
| **Read and write** | The folders you allow, an empty `/tmp` of its own, and its preset's own settings folder |
| **Read only** | System folders (`/usr`, `/etc`, `/opt`) and the folder its program lives in |
| **Not reachable** | The rest of your home folder (SSH keys, browser profiles, game saves, other projects) and the unix sockets your other programs use |
| **Blocked calls** | Loading kernel modules, `ptrace`, `mount`, `bpf` and similar fail with an error |

It sees only its own processes.

## Presets

| Preset | Runs | Notes |
|---|---|---|
| `claude-code` | `claude` | Keeps its login and settings in its own state folder. Its own sandbox is switched off; idc's limits take its place. |
| `codex` | `codex` | Keeps its login and settings in its own state folder. Its own sandbox stays on. |
| `ollama` | `ollama serve` | Writes models straight to `~/.ollama`. Gets `--gpu`. |

Any other program: `idc agent run --allow ~/Projects/x -- <command>`.

## Review or live

- **Review (default):** the agent's changes go to a hidden layer. Your editor, git, builds and games see none of them until `idc agent accept` (all, or only the paths you name). `idc agent discard` throws them away.
- **Live (`--live`):** first a snapshot of each folder, then the agent edits the real folder so you see changes as they happen. `idc agent undo` rolls back to the snapshot; `idc agent forget` keeps the changes and deletes the snapshot.

Other options: `--allow DIR:ro` (read only), `--allow DIR:direct` (read and write with no review or undo), `--net none` (no network), `--mem 8G`, `--gpu`, `--best-effort`.

## Games come first

The agent only gets CPU time nothing else wants (an idle CPU group plus the idle scheduling priority), so it pauses while a game runs. A local model may stall mid-answer while you play.

## Every command

| Command | What it does |
|---|---|
| `idc agent run <preset> [DIR...]` | Run a known agent; each DIR is allowed |
| `idc agent run [options] -- <command>` | Run any program, limited to the folders you allow |
| `idc agent list` | Sessions with pending changes |
| `idc agent diff [SESSION] [--full]` | What the agent changed |
| `idc agent accept [SESSION [PATH...]]` | Keep the changes, all or some paths |
| `idc agent discard [SESSION]` | Throw the changes away |
| `idc agent undo [SESSION]` | Live mode: roll folders back to the start |
| `idc agent forget [SESSION]` | Live mode: keep changes, delete the snapshot |
| `idc agent presets` | What each preset allows |
| `idc agent check` | Which protections this kernel supports |

## What `idc agent` does NOT protect

It reduces what an agent can reach. It does not make escape impossible, and it does not stop an agent from misusing what you give it.

- **Network.** `--net host` is the default. The agent can send anything it can read anywhere on the network and reach every service on this machine (dev servers, databases, the ollama API). Use `--net none` to cut it off. Allowing only chosen hosts is planned for stage 2.
- **What your own tools run, in `--live` and `:direct` folders.** Writes land at once, and tools you run there (git hooks, `.envrc`, build scripts, editor settings) run what the agent wrote, with your full rights. Review mode holds this back until `accept`, and `idc agent diff` warns about `.git/config`, `.git/hooks/` and `.envrc`.
- **Its own credentials.** The agent can read its own API key or login.
- **Secrets folders are found by a short list only** (`~/.ssh`, `~/.gnupg`, browser profiles, keyrings, `~/.password-store`, your home folder itself). Others, such as `~/.aws` or `~/.kube`, give no warning.
- **Kernel bugs** can break any sandbox.
- **`--gpu`** exposes the GPU driver, a large part of the kernel.
- **File reads are not logged**, only changes.
- **32-bit programs** are stopped by the system-call filter, and programs that open a terminal of their own (tmux, `script`) do not work inside.
- **Codex** inside idc has not been tested with a real `codex` yet.

---

<p align="center"><sub><a href="../README.md">Project IDC</a> · <a href="https://vitzso.github.io/idc-kernel/">live page</a></sub></p>
