# Multi-device orchestration

**Read when:** setting up `ctrl` on a second machine, handing off work between `brick`,
`ada`, `office`, and cloud sessions, or syncing datasets and run records.
**Status:** git-first hub convention defined; `brick` initialized, `ada` next for
`minecraft-s2s1`.

## Core pattern: git carries state, Drive/HDD carries bytes

Machines never need to be online at the same time. Every machine clones `ctrl`, reads
`machines.toml` and the active project's `STATUS.md`, does its work locally, and pushes
lightweight updates back to git:

```text
  brick (plan/edit)           ctrl + project repos (public git)      ada / office (GPU)
  edit code & configs  --->   docs/, configs/, src/            --->  pull & run jobs
  read results         <---   runs/*.json + STATUS.md          <---  push run records
                                       |
                        devbox / colab (cloud sessions)
                                       |
             heavy data (datasets, checkpoints, videos, 3DGS scans)
                        Google Drive  <-->  Portable HDD
```

| Layer | Stored in | Examples |
|---|---|---|
| **Code, docs, configs** | `ctrl` (git) | `AGENTS.md`, `machines.toml`, `projects/<name>/configs/*.toml` |
| **State & handoffs** | `ctrl` (git) | `projects/<name>/STATUS.md`, `docs/PLAN.md`, `docs/DECISIONS.md` |
| **Run records** | `ctrl` (git) | `runs/<project>/<YYYY-MM-DD>_<machine>_<id>.json` |
| **Heavy artifacts** | Local SSD + Drive / HDD (never git) | `.pt`/`.safetensors` checkpoints, LeRobot MP4/Parquet datasets, 3DGS `.ply`, rollout videos |

## Handoff checklist between machines

1. **Before switching machines (sender):**
   - Save any new experiment config under `projects/<name>/configs/`.
   - Write a JSON run record in `runs/` (pointing to Drive/HDD for any heavy outputs).
   - Update `projects/<name>/STATUS.md` with what finished, metrics, and the exact next
     step for the target machine.
   - `git commit` and `git push`.
2. **When starting on the next machine (receiver):**
   - `git pull`.
   - Read `projects/<name>/STATUS.md` and `machines.toml` (only what you need).
   - Pull any needed dataset/checkpoint from Drive (`rclone` / `gdrive`) or portable HDD.
3. **Avoid merge conflicts on run records:**
   - Include `<machine>` and a timestamp/short ID in every run record filename so two
     machines running in parallel never touch the same file.

## Onboarding a new machine

1. Clone `ctrl` to the `ctrl_root` listed in `machines.toml`:
   - `brick`: `C:\ctrl`
   - `ada` (WSL2): `/home/ju/ctrl`
   - `office`: `/home/Julian/Projects/ctrl`
2. Fill any `TODO` fields for that machine in `machines.toml` (hostname, env paths,
   free disk) and commit.
3. **Public repo hygiene:** Keep credentials, private hostnames, and employer-confidential
   data out of git (`.env`, `GEMINI_API_KEY`, `$COLAB_ADC_JSON`, `rclone.conf`). On
   borrowed/employer machines (`ada`, `office`), prefer scoped tokens and never leave
   sole copies of data behind.

## Relation to `C:\studio`

`ctrl` shares hardware (`brick`, `ada`, `office`, `devbox`, `colab`) with `C:\studio`,
and the greenhouse capstone will reuse 3DGS scanning habits from `studio` / `volumes`.
Keep the two hubs decoupled: `studio` owns media/captures tooling (`C:\captures`);
`ctrl` owns robotics/capstone plans, prototypes, and run records. If a capstone 3DGS
scan originates in `C:\captures`, reference it by shoot name rather than duplicating
raws into `ctrl`.
