# Colab: headless GPU sessions

**Read when:** running GPU smoke tests or burst PyTorch/CUDA jobs on Google Colab from
`devbox` or a local Linux/WSL2 terminal (`ada`, `office`).
**Status:** working via `google-colab-cli` (`--auth=adc`) on free-tier Tesla T4
(15.6 GB VRAM), proven in `C:\studio`.

## Hardware & limits

- **CLI:** `googlecolab/google-colab-cli` (`v0.8+`, Linux/macOS/WSL2 only — not native
  Windows).
- **GPU:** Free-tier **Tesla T4 (15.6 GB VRAM)**, Python + PyTorch/CUDA preinstalled.
  Family-shared Google AI Pro plans do not pool Colab Compute Units (`0.00` CCU).
- **Storage:** Ephemeral `/content`. Download or push outputs to Drive before stopping.
- **When to use:** Quick CUDA/PyTorch smoke tests or burst GPU runs when `ada` and
  `office` are offline. Use `devbox` for CPU-only cloud work and `cloud_gpu` (A100/L40S)
  for 24–48 GB VLA LoRA fine-tuning.

## Authentication (`--auth=adc`)

### In a remote cloud session (`devbox`)
```bash
pip install -q google-colab-cli
python3 -c 'import os, pathlib; p = pathlib.Path("/tmp/colab_adc.json"); p.write_text(os.environ["COLAB_ADC_JSON"], encoding="utf-8"); os.chmod(p, 0o600)'
export GOOGLE_APPLICATION_CREDENTIALS=/tmp/colab_adc.json
colab --auth=adc whoami
colab --auth=adc usage
```
*(Ensure `$COLAB_ADC_JSON` is saved in the Antigravity project credentials; never print
or commit it.)*

### On a local Linux / WSL2 machine
```bash
gcloud auth application-default login \
  "--scopes=openid,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/userinfo.email,https://www.googleapis.com/auth/colaboratory"
```

## Running jobs

- **One-shot (preferred — auto-stops VM on exit or error):**
  ```bash
  colab --auth=adc run --gpu T4 --timeout 1800 script.py
  ```
- **Iterative session (keeps `/content` warm across runs):**
  ```bash
  colab --auth=adc new -s work --gpu T4
  colab --auth=adc upload -s work /tmp/in.tar /content/in.tar
  colab --auth=adc exec -s work --timeout 600 -f script.py
  colab --auth=adc download -s work /content/out.tar /tmp/out.tar
  colab --auth=adc stop -s work
  ```
- Always verify `colab --auth=adc sessions` afterward (or use an `EXIT` trap) so VMs
  never linger.

## Hard rules & gotchas

1. **Pipe subprocess stdout through Python.** Inside Colab's Jupyter kernel,
   `subprocess.run` writes to the OS fd and appears silent. Read `proc.stdout` line by
   line with `print(..., flush=True)`.
2. **Never pass secrets via `colab --env`.** It writes plaintext into
   `~/.config/colab-cli/history/`. Upload a `0600` file via `colab upload` instead.
3. **Never run `colab drivemount` or `colab auth` headlessly** (hangs waiting on TTY).
4. **Check `colab --auth=adc sessions` before retrying `colab new` after a timeout.**
5. **Pass `--auth=adc` before the subcommand** (`colab --auth=adc exec ...`).
6. **Never run `rclone` inside a Colab runtime.** Colab's backend revokes any runtime
   running `rclone` (`google-colab-cli#364`). For small bundles (<200 MB), use `tar` +
   `colab upload`/`download` from `devbox`. For multi-GB transfers, upload a `0600`
   OAuth config and stream via the Google Drive v3 HTTPS API in Python (`requests` +
   `ThreadPoolExecutor`).
