# ctrl

Start at `README.md`. It routes to the one guide or project brief you need, so don't
read all of `docs/` or `projects/`.

## Rules

- **Machines:** check `machines.toml` before running compute or assuming paths.
  - `brick` is short on memory, disk, and CPU, with no CUDA. Use it for planning,
    writing, steering agents, and lightweight analysis only.
  - `ada` (RTX 3500 Ada 12 GB, WSL2) is borrowed — **never single source** for
    datasets, checkpoints, or irreplaceable files.
  - `office` (RTX 5070 Ti 16 GB, Ubuntu) is employer-owned — personal/academic use OK,
    no commercial work until cleared, and **never single source**.
  - `devbox` (cloud CPU) and `colab` (ephemeral T4 GPU) are per-session/ephemeral;
    push code/records to git and heavy outputs to Drive before stopping.
- **Public repo — no heavy artifacts, secrets, or private data in git.** Never commit
  checkpoints, datasets, videos, 3DGS `.ply` files, API keys, OAuth/ADC JSONs, or
  personal/employer-confidential details. Track runs via lightweight JSON records in
  `runs/`.
- **Config over copy-paste.** New experiments should be a new config file + run record,
  not duplicated scripts (`train_v2.py`, `train_v3.py`).
- **Portable paths.** Never hardcode machine-specific paths in scripts; resolve roots
  from `machines.toml` or CLI args/env vars.
- **Prototypes live in separate repos.** Active prototypes (e.g., `minecraft-s2s1`) live
  in sibling repos (`C:\<name>` on `brick`, `/home/ju/<name>` on `ada`) and are
  referenced by a short brief in `projects/`. Early capstone scoping stays in
  `projects/<name>/`.

## Keeping the docs useful

| Tier | Files | Holds | Limit |
|---|---|---|---|
| 1 | `README.md` | routes only | one screen or two |
| 2 | `docs/PLAN.md`, `docs/DECISIONS.md`, `docs/guides/`, `projects/<name>/README.md` & `STATUS.md` | what is true now | about 200 lines each |
| 3 | `docs/research/YYYY-MM-DD_topic.md` | evidence, literature notes, benchmarks | any |

Before finishing work that changes something here:

1. **The user settles a question:** edit its row in `docs/DECISIONS.md`. Mark it
   `agreed` only if the user explicitly confirmed it; otherwise `proposed`.
2. **Something gets built or changes:** update the relevant project's `STATUS.md`,
   `docs/PLAN.md`, and the state column in `README.md`.
3. **You measured, researched, or compared something:** put the detail in a dated
   `docs/research/YYYY-MM-DD_topic.md` file and only the conclusion in the guide or
   project README, with a link.
4. **New guide:** start with **Read when** and **Status** lines, and add a `README.md`
   row.

State each fact in one place and link to it. Guides and `STATUS.md` describe the
present, so replace old text and let git keep the history. Research files aren't
updated later.
