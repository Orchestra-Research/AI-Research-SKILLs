# Runcrate Troubleshooting Guide

Common operational issues when running ML training, inference, and agent-driven GPU workloads on Runcrate, with concrete fixes.

## Provisioning & Stock Issues

### Requested GPU type or region is out of stock

**Symptom:** `create_instance` or `run_job` fails with capacity/availability error.

**Fixes:**
1. Query live in-stock inventory first instead of assuming yesterday's stock or region is still available:
   ```bash
   runcrate instances types --gpu H200
   curl -fsSL https://www.runcrate.ai/gpus.json | jq '[.offers[] | select(.gpu | test("H200|H100"))]'
   ```
2. For jobs (`run_job` / `runcrate run`), pass an ordered fallback list so Runcrate picks the first available SKU:
   ```bash
   runcrate run --gpu H200_nvl,H100,A100-80GB --max-runtime 2h -- python train.py
   ```
3. Check host system RAM before loading large checkpoints (>50 GB): pick an offer with at least `1.5x` to `2x` checkpoint size in host RAM so safetensors loading does not OOM the host.

### Launch fails due to balance or environment budget

**Symptom:** Instance or job launch is rejected before provisioning.

**Checks:**
- Runcrate uses prepaid credits (minimum top-up `$10`, credits never expire). Launching an instance requires at least `$10` or 1 hour of the requested machine's hourly rate, whichever is higher.
- Check environment spend caps via MCP `get_environment_budget` (at 100% of the monthly cap, launches fail and running machines stop; only workspace owners/admins can raise the cap in the dashboard).

## Auto-Stop & Data Persistence

### Instance stopped unexpectedly and local files are gone

**Cause:** `--max-runtime` or `--idle-stop` triggered. Auto-stop **terminates** the instance (stopping billing immediately) and wipes local ephemeral disk rather than pausing.

**Diagnostics & prevention:**
```bash
# Inspect exact stop reason on a terminated or running instance
runcrate instances info <name-or-id>
```
1. For any experiment that produces checkpoints, create and attach a persistent storage volume (`--volume <volume-id>` or MCP `storage_id`) and write checkpoints to the mounted volume path.
2. Extend an active run before it reaches its ceiling:
   ```bash
   runcrate instances auto-stop <name-or-id> --max-runtime 8h --idle-stop 45m
   ```
3. Remember `--idle-stop` triggers when GPU utilization stays under 5% and no SSH, web terminal, or editor session is connected (for long CPU-only preprocessing steps, bump `--idle-stop` or temporarily disable it with `--idle-stop off`, keeping `--max-runtime` set).

## Networking, SSH & File Transfers

### Cannot reach a running vLLM / Gradio / Jupyter port

**Cause:** New environments allow only inbound SSH (port 22) by default.

**Fix (preferred, no firewall edit required):**
1. Bind the server to `0.0.0.0` (not `127.0.0.1`), e.g. `vllm serve ... --host 0.0.0.0 --port 8000`.
2. Create an HTTPS instance link via MCP `create_instance_link(instance_id, port=8000, access="workspace")` to expose `https://8000-<instance>.runcrate.app` with workspace auth (or `access="ips"` with an IP allowlist).
3. Only open raw TCP ports via `add_firewall_rule` (workspace owner/admin required) when non-HTTP protocols are needed.

### `runcrate cp` or MCP `file_upload` / `file_download` rejects large files

**Cause:** Direct API/CLI file copy endpoints are capped at 10 MB per file (designed for scripts, configs, and JSON logs).

**Fixes:**
- Pull weights and datasets directly onto the GPU instance with `HF_HUB_ENABLE_HF_TRANSFER=1 hf download <repo>` or `curl`/`rsync` over SSH (`runcrate ssh`).
- Write large outputs or model checkpoints to a persistent volume, or push trained adapters directly to Hugging Face Hub / object storage (`$0` egress on Runcrate).

## GPU Runtime & Driver Compatibility

### `pip install` fails with `externally-managed-environment` (PEP 668)

**Cause:** Ubuntu 24.04 base images protect system Python.

**Fix:** Always create an isolated virtualenv before installing packages:
```bash
uv venv --python 3.12 /tmp/work-venv && source /tmp/work-venv/bin/activate
# Or without uv:
python3 -m venv --system-site-packages /tmp/work-venv && source /tmp/work-venv/bin/activate
```

### PyTorch CUDA 13.0 wheels fail CUDA init on R570 host drivers

**Symptom:** `torch.cuda.is_available()` returns `False` or raises a driver-too-old error on hosts with NVIDIA driver `570.x` when running `torch+cu130`.

**Fix (without rebooting):** Unpack NVIDIA's official `cuda-compat-13-0` user-space forward-compatibility package and prepend it to `LD_LIBRARY_PATH`:
```bash
mkdir -p /tmp/cuda-compat
curl -fLsS "https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-compat-13-0_580.196.11-1ubuntu1_amd64.deb" -o /tmp/cuda-compat-13-0.deb
dpkg-deb -x /tmp/cuda-compat-13-0.deb /tmp/cuda-compat
export LD_LIBRARY_PATH="/tmp/cuda-compat/usr/local/cuda-13.0/compat:${LD_LIBRARY_PATH:-}"
```

### JIT kernel compilation (`FlashInfer` / `DeepGEMM`) fails when `/usr/local/cuda` is missing

**Fix:** Point `CUDA_HOME` at the Python venv's `nvidia/cu13` (or `cu12`) package directory and ensure `lib64 -> lib` and `libcudart.so` symlinks exist before starting `vllm serve` or `sglang`:
```bash
export CUDA_HOME="$(python -c 'import pathlib, sys; print(pathlib.Path(sys.prefix)/"lib"/f"python{sys.version_info.major}.{sys.version_info.minor}"/"site-packages/nvidia/cu13")')"
export PATH="$CUDA_HOME/bin:$PATH"
ln -sfn "$CUDA_HOME/lib" "$CUDA_HOME/lib64"
[ -e "$CUDA_HOME/lib/libcudart.so" ] || ln -sf libcudart.so.13 "$CUDA_HOME/lib/libcudart.so"
export LD_LIBRARY_PATH="$CUDA_HOME/lib:${LD_LIBRARY_PATH:-}"
```

## Cleanup Checklist (Avoid Lingering Charges)

```bash
# Confirm zero active instances and zero running/queued jobs
runcrate ps
runcrate jobs list --status running,queued
```
For multi-node clusters (which have no auto-stop), always call MCP `delete_cluster` immediately after collecting results.
