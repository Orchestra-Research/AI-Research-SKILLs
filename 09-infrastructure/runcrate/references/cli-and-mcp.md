# Runcrate CLI, MCP & Public API Reference

Detailed command and tool reference for operating Runcrate instances, jobs, volumes, clusters, and live pricing lookups.

## Public Pricing & Stock Endpoints (No Auth Required)

| Endpoint | Format | Use Case |
| --- | --- | --- |
| `https://www.runcrate.ai/pricing.md` | Markdown | Quick agent-readable table of live in-stock GPU rates and timestamps |
| `https://www.runcrate.ai/gpus.json` | JSON | Machine-readable catalog (`gpus[]` summaries + `offers[]` live in-stock configs) |
| `https://www.runcrate.ai/api/gpu-pricing` | JSON | Same live schema as `/gpus.json` with CORS enabled for browser tools |

### `offers[]` Schema (Live In-Stock Configurations Only)

Sold-out configurations are omitted from `offers[]`. Each entry exposes:

```json
{
  "gpu": "H200 NVL 141GB",
  "form_factor": "NVL",
  "interconnect": "NVLink",
  "gpu_count": 1,
  "vram_gb": 141,
  "price_per_gpu_hour": 4.67,
  "pricing": "on_demand",
  "region": "Frankfurt, Germany",
  "country_code": "DE"
}
```

Filter in-stock configs before launching:

```bash
curl -fsSL https://www.runcrate.ai/gpus.json | \
  jq '[.offers[] | select(.gpu_count == 1 and .vram_gb >= 80)] | sort_by(.price_per_gpu_hour) | .[:5]'
```

## CLI Command Reference

Install: `curl -sSL https://runcrate.ai/install.sh | sh` (Linux/macOS), `brew install runcrateai/tap/runcrate` (Homebrew), or `irm https://runcrate.ai/install.ps1 | iex` (Windows). `rc` is installed as a short alias.

### Authentication & Config

| Command | Description |
| --- | --- |
| `runcrate login` | Authenticate via browser OAuth (environment-scoped) |
| `runcrate logout` | Clear local session credentials |
| `runcrate mcp install` | Auto-configure `https://mcp.runcrate.ai/mcp` in detected local coding agents |
| `runcrate config set url <url>` | Override API origin (default `https://runcrate.ai`, or env `RUNCRATE_API_URL`) |

### Instances

| Command | Description |
| --- | --- |
| `runcrate instances types [--gpu <name>]` | List live GPU types, counts, regions, and hourly rates |
| `runcrate instances create --name <n> --gpu <g> [--gpu-count N] [--max-runtime 4h] [--idle-stop 30m] [--volume <id>]` | Launch an on-demand GPU instance with auto-stop guardrails |
| `runcrate ps` / `runcrate instances list [-q]` | List running instances (`-q` for IDs only) |
| `runcrate instances info <name-or-id>` | Inspect IP, GPU, cost, max runtime, idle stop, auto-stop timestamp, and stop reason |
| `runcrate instances status <name-or-id>` | Check live boot/running state |
| `runcrate instances auto-stop <name-or-id> --max-runtime 8h --idle-stop off` | Update or disable auto-stop timers on a running instance |
| `runcrate ssh <name-or-id> [-- <cmd>]` | Open interactive keyless SSH shell or execute a single remote command |
| `runcrate cp <src> <dst>` | Copy files (up to 10 MB) to/from `<instance>:/path` |
| `runcrate instances delete <name-or-id>` | Terminate instance immediately and stop billing |

### Bounded Jobs & Schedules

| Command | Description |
| --- | --- |
| `runcrate run --gpu <g1,g2> --max-runtime 2h [--code .] [--volume <id>] [--env K=V] [--retries N] [--tag k=v] [--detach] -- <cmd>` | Run a self-terminating job on a fresh GPU box in `/workspace` |
| `runcrate run --gpu <g> --params sweep.json --max-parallel 4 --max-runtime 1h -- '<cmd>'` | Run a parameterized job group with bounded concurrency |
| `runcrate jobs list [--status running,queued] [--tag k=v] [--group <id>] [--since 24h] [--json]` | List recent jobs |
| `runcrate jobs status <id>` | Inspect exit code, attempts, final cost, tags, and outputs |
| `runcrate jobs logs <id> [-f]` | Print or stream job logs |
| `runcrate jobs wait <id> [--timeout 2h]` | Block until job finishes |
| `runcrate jobs artifacts <id>` | List files written to `$RUNCRATE_OUTPUT_DIR` |
| `runcrate jobs download <id> [path...] [-o dir]` | Download job artifacts locally |
| `runcrate jobs rerun <id> [--gpu <g>] [--env K=V]` | Re-run a previous job with optional overrides |
| `runcrate jobs cancel <id>` | Cancel a running/queued job and stop billing |
| `runcrate schedule create ...` | Schedule one-time (`run_at`) or recurring (`cron` + timezone) GPU jobs |

### Volumes & Billing

| Command | Description |
| --- | --- |
| `runcrate volumes create ...` | Create a persistent volume that survives instance/job termination (`$0` egress) |
| `runcrate volumes list` | List persistent storage volumes |
| `runcrate billing balance` | Inspect workspace prepaid balance |

## MCP Tool Reference (`https://mcp.runcrate.ai/mcp`)

| Category | Tools | Notes |
| --- | --- | --- |
| **Discovery** | `list_gpu_types` | Filter by `gpu`, `region`, `gpu_count`; returns live hourly prices and `type_id` |
| **Jobs** | `run_job`, `get_job`, `list_jobs`, `get_job_logs`, `cancel_job` | `run_job` accepts ordered `gpu` fallback array and mandatory `max_runtime_minutes`; pass secrets in `variables` |
| **Instances** | `create_instance`, `list_instances`, `ssh_execute`, `set_instance_auto_stop`, `delete_instance` | Always set `max_runtime_minutes` (5 to 10080) and `idle_shutdown_minutes` (5 to 1440) when unattended |
| **Files & Storage** | `file_upload`, `file_download`, `create_volume`, `delete_volume` | `file_upload`/`file_download` handle files up to 10 MB; attach `storage_id` for persistent datasets/checkpoints |
| **Clusters** | `cluster_offers`, `create_cluster`, `get_cluster`, `delete_cluster` | Multi-machine Ethernet clusters (1, 2, 4, or 8 GPUs/node); no auto-stop, so explicitly `delete_cluster` when finished |
| **Networking** | `create_instance_link`, `list_instance_links`, `delete_instance_link`, `list_firewall_rules`, `add_firewall_rule`, `update_firewall_rule`, `remove_firewall_rule` | HTTPS links serve `http://0.0.0.0:<port>` at `https://<port>-<instance>.runcrate.app` (`workspace`, `public`, or `ips` access) without firewall changes |
| **Schedules & Spend** | `create_schedule`, `get_environment_budget` | Budget caps enforce hard stop at 100%; confirm before destructive deletions |

## Multi-Node Cluster Guidance

Clusters via `cluster_offers` + `create_cluster` run over Ethernet rather than InfiniBand:
- **Best fit:** Ray task/actor pools, hyperparameter sweeps, parallel data generation, batch evaluation, and independent job arrays.
- **Not ideal for:** Tightly coupled multi-node tensor-parallel or all-reduce pre-training across machines (prefer a single 8x NVLink node such as `8x H200`, `8x B200`, `8x B300`, or `8x MI300X` for single-model training).
- **Billing behavior:** A cluster starts all-or-nothing, bills from when every node is ready, and has **no auto-stop**, so always call `delete_cluster` immediately after collecting results.
