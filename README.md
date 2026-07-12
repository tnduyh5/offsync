# offsync

Offload heavy dev & AI-agent workloads (Claude Code, Codex, builds, long-running
scripts) to a spare machine — a Mac mini, a home server — over SSH, while keeping
a **live two-way mirror** of every repo on your laptop: source, `.env`, `.git`
and all. Open the local copy and deploy/test any time, as if the work happened
on your own machine.

```
laptop (light, mobile)                 remote box (does the heavy lifting)
┌────────────────────┐   Mutagen sync   ┌──────────────────────────────┐
│  live mirror of    │ ◄══════════════► │  repos + agent sessions      │
│  repos (.env, .git)│    (SSH, e.g.    │  running in tmux, persistent │
│  offsync CLI       │    Tailscale)    │  across disconnects          │
└────────────────────┘                  └──────────────────────────────┘
```

Built for the "my laptop is melting from six agent sessions" problem.

## Requirements

- **Local**: [Mutagen](https://mutagen.io) (`brew install mutagen-io/mutagen/mutagen`), `rsync`, SSH key auth to the remote
- **Remote**: sshd, `tmux`, `rsync`
- A stable address for the remote — [Tailscale](https://tailscale.com) is perfect

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/tnduyh5/offsync/main/offsync -o ~/.local/bin/offsync
chmod +x ~/.local/bin/offsync
```

## Quick start

```bash
offsync init                 # one-time: remote host, remote root, local root
offsync add my-api my-web    # offload repos: initial copy + continuous sync
offsync go my-api            # tmux session on the remote, in the repo dir
                             #   → run your agent there; Ctrl-b d to detach
offsync ls                   # sync status + remote tmux sessions
```

Everything the agent does on the remote — edits, commits, new `.env` files —
appears on your laptop within seconds. Close the lid, take the laptop away:
sessions keep running on the remote; the mirror catches up when you're back.

## Commands

| Command | What it does |
|---|---|
| `offsync init` | Interactive setup, writes `~/.config/offsync/config` |
| `offsync add <repo\|path>...` | Offload repo(s). Accepts names under the local root, or any path |
| `offsync add --all` | Offload every git repo under the local root |
| `offsync go [repo] [name]` | Attach a persistent tmux session on the remote (no arg: list; extra name = parallel session) |
| `offsync ls` | Sync status of all offloaded repos + remote tmux sessions |
| `offsync pause` / `resume <repo>` | Temporarily stop / restart syncing |
| `offsync rm <repo> [--purge]` | Stop syncing; `--purge` also deletes the remote copy |
| `offsync doctor` | Health-check SSH, Mutagen, tmux, latency |

## How it syncs (and how it fails safe)

- **Two-way, remote wins conflicts** (`two-way-resolved`, alpha = remote).
  The remote is where work happens; treat the laptop copy as read-mostly.
  Editing a file on the laptop while the remote *isn't* touching it syncs back fine.
- **`.env` and `.git` are synced** — your laptop mirror has real branch state and
  secrets, ready to run. Cross-machine `git worktree` dirs are the one thing that
  won't survive the trip (absolute paths); recreate those remotely.
- **Build artifacts are not synced**: `node_modules`, `.next`, `dist`, `build`,
  `.venv`, caches. Run installs per machine (both sides keep their own).
  Customize via `IGNORES` in the config.
- **Root deletion halts, doesn't propagate.** If a synced repo's root directory is
  deleted on either side, Mutagen stops the session instead of mirroring the
  deletion. Ordinary in-repo deletions *do* sync — a mirror is not a backup;
  keep pushing to git.
- Transport is plain SSH (on top of WireGuard if you use Tailscale). No third-party
  relay touches your files.

## FAQ

**Why not just `git push`/`pull`?** You'd lose `.env`, untracked files, and
work-in-progress, and you'd be pulling manually all day. offsync mirrors the
working tree continuously.

**Why not VS Code Remote / SSH-only?** Those leave your laptop with *no* local
copy. The point of offsync is you can grab your laptop, walk away, and still
have every repo — current to the last few seconds — ready to run offline.

**Can both machines edit at once?** Same file at the same moment: the remote
version wins (that's the deliberate policy, not a race). Different files: fine.

**Laptop was asleep for a week?** Sync resumes and reconciles on wake; the
remote (alpha) wins any overlaps.

## License

MIT
