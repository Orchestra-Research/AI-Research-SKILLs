---
name: runcrate-gpu-cloud
description: On-demand AI cloud for renting NVIDIA and AMD GPUs, running self-terminating GPU jobs with runtime caps, managing persistent volumes, and operating GPU compute via MCP or CLI. Use when launching on-demand GPUs with zero egress fees, running bounded training or benchmark commands that auto-terminate on exit, or giving coding agents spend-capped GPU access.
version: 1.0.0
author: Orchestra Research
license: MIT
tags: [Infrastructure, GPU Cloud, Training, Inference, MCP, CLI, Runcrate]
---

# Runcrate AI Cloud

Run ML training, fine-tuning, evaluation, and inference on on-demand NVIDIA and AMD GPUs through the Runcrate CLI or streamable HTTP MCP server (`https://mcp.runcrate.ai/mcp`), with prepaid credits, `$0` egress fees, and mandatory runtime/idle auto-stop guardrails.

## When to Use Runcrate

**Use Runcrate when:**
- Running bounded training, fine-tuning, or benchmark commands as self-terminating GPU jobs (`runcrate run` / MCP `run_job`) so billing stops the moment the command exits
- Launching on-demand single-GPU or multi-GPU (1x to 8x) instances across NVIDIA (`B300`, `B200`, `H200`, `H200 NVL`, `H100`, `A100`, `RTX PRO 6000`, `RTX 5090`, `RTX 4090`, `L40S`) and AMD (`MI300X`, `MI350X`) with keyless SSH
- Giving a coding agent (Claude Code, Codex, Cursor, Gemini CLI, VS Code, OpenCode) OAuth-authenticated, environment-budget-capped GPU tools via MCP without copying API keys into config files
- Moving large checkpoints or datasets without egress charges (`$0` egress on instances and storage volumes)
- Starting multi-node Ethernet clusters (1, 2, 4, or 8 GPUs per node) for Ray tasks, sweeps, or independent job arrays

**Use alternatives instead:**
- **Modal:** When you need sub-second serverless autoscaling endpoints or Python-decorated stateless functions
- **SkyPilot:** When orchestrating workloads across multiple cloud accounts with automated cross-cloud spot failover
- **Lambda Labs:** When you specifically need large InfiniBand multi-node Slurm clusters (16+ GPUs) for tightly coupled distributed pre-training

## Quick Start

### Connect via MCP (Recommended for Agents)

Add the streamable HTTP MCP server (`https://mcp.runcrate.ai/mcp`). Sign-in runs through browser OAuth on first tool use and scopes the session to one environment and its monthly spend cap:

```bash
# Claude Code (then run /mcp to sign in)
claude mcp add --transport http --scope user runcrate https://mcp.runcrate.ai/mcp

# Codex
codex mcp add runcrate --url https://mcp.runcrate.ai/mcp

# Gemini CLI
gemini mcp add --transport http --scope user runcrate https://mcp.runcrate.ai/mcp
```

For Cursor (`~/.cursor/mcp.json`), VS Code, or OpenCode snippets, fetch `https://www.runcrate.ai/mcp.md`.

### Connect via CLI

Install the standalone `runcrate` CLI (`rc` alias included) and sign in via browser OAuth:

```bash
# macOS / Linux
curl -sSL https://runcrate.ai/install.sh | sh

# Or Homebrew
brew install runcrateai/tap/runcrate

# Authenticate in browser
runcrate login
```

## Live Pricing & Stock Check (Always Run First)

On-demand stock and per-GPU-hour rates vary by region and node size. Always query live availability before launching instead of relying on cached prices:

```bash
# Public Markdown summary (no sign-in required)
curl -fsSL https://www.runcrate.ai/pricing.md

# Public JSON feed (top-level offers[] lists live in-stock configs only)
curl -fsSL https://www.runcrate.ai/gpus.json | jq '.offers[:3]'

# Authenticated CLI lookup filtered by GPU family
runcrate instances types --gpu H200
```

Via MCP, call `list_gpu_types` (optional `gpu`, `region`, `gpu_count` filters) to inspect live hourly rates and type IDs.

## Workflow 1: Bounded Single-Command GPU Job (Preferred for Scripts & Sweeps)

Use a job whenever a workload has a defined exit condition (training run, evaluation, benchmark). Runcrate boots a fresh machine, runs the command under bash in `/workspace`, saves artifacts written to `$RUNCRATE_OUTPUT_DIR`, and terminates the machine automatically on exit.

### Checklist
- [ ] Check live price and stock (`runcrate instances types` or `list_gpu_types`)
- [ ] Choose a realistic `--max-runtime` upper bound (`5m` to `168h`)
- [ ] Pass secrets via `--env` / MCP `variables` (never inline inside the command string)
- [ ] Provide ordered GPU fallbacks if primary stock is tight (e.g., `H100,A100-80GB`)
- [ ] Attach a persistent volume (`--volume` / `storage_id`) if outputs exceed small file downloads

### CLI Example

```bash
# Single training job with ordered GPU fallback, local code upload, and runtime cap
runcrate run \
  --gpu H100,A100-80GB \
  --code . \
  --max-runtime 2h \
  --retries 2 \
  --env HF_TOKEN="$HF_TOKEN" \
  --tag project=finetune \
  -- python train.py --epochs 3

# Detach and follow logs or download artifacts later
runcrate jobs list --status running,queued
runcrate jobs logs <job-id> -f
runcrate jobs status <job-id>
runcrate jobs artifacts <job-id>
runcrate jobs download <job-id> -o ./outputs
```

### Parameter Sweep Example

```bash
# Fan out a JSON parameter grid with bounded parallelism
runcrate run \
  --gpu L40S \
  --params sweep.json \
  --max-parallel 4 \
  --max-runtime 1h \
  -- 'python eval.py --lr $LR --seed $SEED'
```

### MCP Flow

1. Call `run_job` with `gpu` (string like `"H200_nvl"` or ordered fallback list like `["H200_nvl", "H100", "A100-80GB"]`), `command`, `max_runtime_minutes` (1 to 10080), and `variables` for tokens.
2. Stream output cleanly with `get_job_logs` using cursor pagination (`after` + `follow: true`) until `done` is `true`.
3. Call `get_job` to verify `exit_code == 0` and exact final cost.

## Workflow 2: Interactive GPU Instance with Auto-Stop

Use an instance when you need interactive SSH, iterative debugging, or a long-lived inference server. Always configure both `--max-runtime` and `--idle-stop` so forgotten machines never burn balance.

### Checklist
- [ ] Confirm live GPU rate and host RAM/disk fit model weights
- [ ] Set `--max-runtime` (`5m` to `168h`) and `--idle-stop` (`5m` to `24h`; triggers when GPU utilization stays `<5%` with no active SSH/terminal/editor session)
- [ ] Attach a persistent volume if files must survive termination (auto-stop terminates the instance and wipes local disk)
- [ ] Copy results off before deleting, then verify zero instances remain (`runcrate ps`)

### CLI Example

```bash
# Provision 1x H200 NVL 141GB with 4h max runtime and 30m idle auto-stop
runcrate instances create \
  --name vllm-dev \
  --gpu H200_nvl \
  --gpu-count 1 \
  --max-runtime 4h \
  --idle-stop 30m

# Verify GPU and copy scripts over keyless ephemeral-cert SSH
runcrate ssh vllm-dev -- nvidia-smi
runcrate cp ./serve.sh vllm-dev:/workspace/serve.sh
runcrate ssh vllm-dev

# Extend runtime before a longer experiment if needed
runcrate instances auto-stop vllm-dev --max-runtime 8h --idle-stop 45m

# Terminate immediately when finished (stops billing at once)
runcrate instances delete vllm-dev
runcrate ps
```

### Exposing an HTTP API or App Over HTTPS

When serving an OpenAI-compatible inference server (such as vLLM or SGLang) on `0.0.0.0:8000`, create a managed HTTPS link (`https://<port>-<instance>.runcrate.app`) without opening public firewall ports:
- MCP: `create_instance_link` with `instance_id`, `port: 8000`, and `access` (`workspace` default, `public`, or `ips` allowlist).
- Clean up with `delete_instance_link` when done.

## Persistent Volumes & Checkpoints

Local instance disks are deleted whenever an instance terminates or auto-stop fires. Use persistent volumes for datasets, Hugging Face caches, and training checkpoints that must survive across runs:

```bash
# Create a persistent volume and list volume IDs
runcrate volumes create --name train-cache --size 200
runcrate volumes list

# Attach to either an interactive instance or a self-terminating job
runcrate run --gpu H200_nvl --volume <volume-id> --max-runtime 3h -- python train.py
runcrate instances create --name dev --gpu H100 --volume <volume-id> --max-runtime 4h --idle-stop 30m
```

Via MCP, pass the volume ID as `storage_id` to `run_job` or `create_instance`. Data transfer out of instances and storage volumes carries `$0` egress fees.

## Workflow 3: Spend Safety & Verification Loop

Before and after every agent-driven GPU session:

1. **Check budget and balance:** Call `get_environment_budget` (or CLI `runcrate billing balance`) before launching. Launches fail and running instances stop at 100% of the environment's monthly budget cap.
2. **State hourly rate before launch:** Confirm `gpu_count * hourly_rate` and `--max-runtime` with the user for any non-trivial run.
3. **Preserve artifacts before stop:** Local disk is deleted on termination; copy outputs off via `runcrate cp` / `file_download` (up to 10 MB per call) or write checkpoints to a mounted persistent volume (`create_volume` / `runcrate volumes create`).
4. **Verify teardown:** Run `runcrate ps` and `runcrate jobs list --status running,queued` (MCP `list_instances` and `list_jobs`) to confirm zero lingering compute.

## Common Issues

| Issue | Likely Cause | Fix |
| --- | --- | --- |
| Requested GPU unavailable | Regional stock changed | Query live `runcrate instances types` / `list_gpu_types` or pass an ordered fallback list (`--gpu H200_nvl,H100`) |
| Instance terminated early | `--max-runtime` or `--idle-stop` fired | Inspect `runcrate instances info <name>` (`Stop reason`); extend via `runcrate instances auto-stop` or mount a volume |
| Launch rejected on balance | Balance below `$10` or 1h of machine cost, or env cap hit | Check `get_environment_budget` / `runcrate billing balance`; top up in dashboard (minimum `$10`, prepaid credits never expire) |
| Large file transfer fails | `file_upload` / `file_download` (`runcrate cp`) cap is 10 MB | Pull datasets/models directly on the GPU box (`hf download` / `curl`) or mount a persistent volume |
| CUDA 13 wheel fails on older host driver | Container wheel needs driver `>=580` on R570 host | Unpack NVIDIA `cuda-compat-13-0` into `/tmp` and prepend its `compat/` directory to `LD_LIBRARY_PATH` |

## References

- [`references/cli-and-mcp.md`](references/cli-and-mcp.md): Full CLI command table, MCP tool catalog, public pricing API schema, volumes, firewall, HTTPS links, and clusters
- [`references/troubleshooting.md`](references/troubleshooting.md): Detailed diagnostics for capacity fallbacks, auto-stop recovery, SSH/firewall rules, storage workflows, and CUDA/ROCm runtime pitfalls
