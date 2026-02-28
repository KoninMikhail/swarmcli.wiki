# Deploy Flow

What happens when you run `swarmcli deploy`.

## Overview

```
swarmcli deploy my-app
        │
        ▼
  1. Validate configuration
  2. Acquire deployment lock
  3. Save checkpoint (for rollback)
  4. Sync secrets (if --with-secrets)
  5. Sync Git repositories
  6. Build Docker images
  7. Export TAG_* variables
  8. Load variables (globals → endpoints → variables)
  9. Run pre-deploy.sh hook
 10. Inject resources + Dozzle labels
 11. docker stack deploy
 12. Wait for service readiness
 13. Run post-deploy.sh hook
 14. Save deploy history
 15. Release lock
        │
        ▼
      Done ✓
```

## Stage Details

### 1. Configuration Validation

Checks: stack directory exists, `docker-stack.yml` present, `services.yaml` valid, repositories exist, required secrets present.

### 2. Deployment Lock

Atomic lock prevents parallel deploys of the same stack. If another deploy is running:

```
✗ cannot acquire deployment lock
✗ another deployment is in progress
```

### 3. Checkpoint

Current state saved for rollback in `stacks/<stack>/.deploy/checkpoint.json`.

### 4–5. Sync

Secrets synced from `SECRETS_ROOT` to Docker Swarm (if `--with-secrets`). Git repositories cloned or fetched for each `type: git` service.

### 6. Image Build

Each `type: git` service is built with retry logic:

```bash
docker build -f Dockerfile -t local/api:server-dev-abc1234 \
  --build-arg NODE_ENV=production .
```

### 7–8. Variables

TAG variables exported, then variables loaded in priority order:

1. `endpoints.yaml` → `SERVICE_*`
2. `globals.yaml` → `GLOBAL_*`
3. `variables.yaml` common
4. `variables.yaml` runtime.env

### 9–10. Pre-deploy + Resource Injection

Hook runs, then resources from `resources.yaml` and Dozzle labels are injected into the compose file.

### 11–12. Deploy + Readiness

```bash
docker stack deploy -c <composed-file> my-app
```

Replicas checked every 2s until all running or timeout.

### 13–15. Post-deploy + History

Hook runs on success, history saved to `.deploy/history.jsonl`, lock released.

## Deploy Modes

| Mode | Command | What It Does |
|------|---------|-------------|
| **Full** | `swarmcli deploy my-app` | Sync → Build → Deploy |
| **Config only** | `swarmcli deploy my-app --config-only` | Skip sync/build, apply config changes |
| **No build** | `swarmcli deploy my-app --no-build` | Sync (for SHA) → Deploy without build |
| **Specific service** | `swarmcli deploy my-app --service api` | Only sync/build/deploy one service |
| **Feature branch** | `swarmcli deploy my-app --service api --branch feature/x` | Deploy from specific branch |
| **Dry run** | `swarmcli deploy my-app --dry-run` | Preview without execution |

## Deploy Flags

| Flag | Description |
|------|-------------|
| `--profile <name>` | Override default profile (optional) |
| `--service <name>` | Deploy specific service |
| `--branch <name>` | Branch for previous `--service` |
| `--commit <sha>` | Commit for previous `--service` |
| `--with-secrets` | Sync secrets before deploy |
| `--no-build` | Skip image build |
| `--config-only` | Config only, no rebuild |
| `--force` | Force rebuild |
| `--no-cache` | Disable Docker cache |
| `--parallel` | Parallel image build |
| `--prune` | Remove old images after deploy |
| `--dry-run` | Preview without execution |

## Error Handling

| Error | What Happens |
|-------|-------------|
| Validation error | Deploy aborted before any work |
| Build error | Deploy aborted, lock released |
| Readiness timeout | Diagnostics shown (task status, logs, hints) |
| Hook error (pre-deploy) | Deploy aborted |
| Hook error (post-deploy) | Warning, deploy considered successful |

## Rollback

```bash
# Rollback to previous version
swarmcli rollback my-app

# Rollback 2 versions back
swarmcli rollback my-app --to-version 2

# Preview rollback
swarmcli rollback my-app --dry-run
```

Rollback reads deploy history, finds previous successful deploy, rebuilds images from those commits, and deploys.

## Cancellation

SwarmCLI supports graceful cancellation (Ctrl+C or CI cancel):

| Stage | Behavior |
|-------|----------|
| validate | Immediate termination |
| sync | Interrupts git clone/fetch |
| build | Interrupts docker build, cleans dangling images |
| deploy | Atomic operation, may leave partial stack |
| verify | Interrupts readiness wait |

## Exit Codes

| Code | Description |
|------|-------------|
| 0 | Success |
| 1 | Validation or configuration error |
| 2 | Build or deploy error |
| 3 | Missing secrets |
| 130 | Deploy cancelled (SIGINT) |

---

See also: [[CLI-Reference]], [[Troubleshooting]]
