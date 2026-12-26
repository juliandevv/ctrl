# Run records

**Read when:** logging an experiment/eval run or querying past results across machines.

Every meaningful experiment, benchmark, or rollout writes one small JSON file here so
agents and humans can compare results without reading raw logs or downloading heavy
checkpoints.

## Naming convention

```text
runs/<project>/<YYYY-MM-DD>_<machine>_<short-id>.json
```

Including `<machine>` and a short ID prevents merge conflicts when `ada`, `office`, and
`colab`/`cloud_gpu` run jobs independently.

## Minimal schema

```json
{
  "run_id": "2026-12-27_ada_m1-chop-trees",
  "project": "minecraft-s2s1",
  "date": "2026-12-27T18:30:00Z",
  "machine": "ada",
  "git_commit": "abc1234",
  "config": "projects/minecraft-s2s1/configs/default.toml",
  "model": "steve-1-text (VPT + MineCLIP + CVAE)",
  "status": "pass",
  "metrics": {
    "mean_hz": 20.0,
    "peak_vram_gb": 6.4,
    "ticks": 400
  },
  "artifacts": {
    "video": "gdrive:ctrl/minecraft-s2s1/2026-12-27_ada_m1-chop-trees.mp4",
    "checkpoint": null
  },
  "notes": "Steady 20 Hz with VirtualGL + fp16 autocast."
}
```

## Rules

- Keep records small (a few KB max). Never embed base64 images or raw per-tick dumps.
- Point `artifacts` to Drive (`gdrive:...`) or a local/HDD label — never commit binary
  outputs to git.
- Write a dated `docs/research/YYYY-MM-DD_<topic>.md` note only when a set of runs
  teaches a reusable lesson; move proven conclusions into the project `README.md`.
