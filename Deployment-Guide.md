# Deployment Guide

How to deploy, monitor, and manage deployments with SwarmCLI.

## Basic Deploy

```bash
swarmcli deploy my-app
```

What happens: validate -> sync repos -> build images -> deploy to Swarm -> wait for readiness.

See [[Deploy-Flow]] for the full stage-by-stage breakdown.

## Deploy Modes

| Mode | Command | What It Does |
|------|---------|-------------|
| **Full** | `swarmcli deploy my-app` | Sync + Build + Deploy |
| **Config only** | `swarmcli deploy my-app --config-only` | Deploy with current tags, skip sync/build |
| **No build** | `swarmcli deploy my-app --no-build` | Sync (for SHA) + Deploy, skip build |
| **Force rebuild** | `swarmcli deploy my-app --force` | Clean rebuild, no cache |
| **Dry run** | `swarmcli deploy my-app --dry-run` | Preview without execution |

**When to use each:**
- **Config only** — changed `variables.yaml` or `docker-stack.yml`, code unchanged
- **No build** — images already built (CI/CD pipeline)
- **Force rebuild** — cache issues, need clean build

## Deploy Flags

| Flag | Description |
|------|-------------|
| `--profile <name>` | Override default profile (optional) |
| `--service <name>` | Deploy specific service |
| `--branch <name>` | Branch for previous `--service` |
| `--commit <sha>` | Commit for previous `--service` (requires `--branch`) |
| `--with-secrets` | Sync secrets before deploy |
| `--no-build` | Skip image build |
| `--config-only` | Config only, no rebuild |
| `--force` | Force rebuild |
| `--no-cache` | Disable Docker cache |
| `--parallel` | Parallel image build (up to 4) |
| `--prune` | Remove old images after deploy |
| `--dry-run` | Preview without execution |

## Targeting Specific Services

### One Service

```bash
swarmcli deploy my-app --service api
```

### Feature Branch

```bash
swarmcli deploy my-app --service api --branch feature/new-api
```

### Multiple Services, Different Branches

```bash
swarmcli deploy my-app \
  --service api --branch feature/auth --commit abc1234 \
  --service web --branch develop \
  --service worker
```

### Override Profile

By default, SwarmCLI uses the profile saved via `swarmcli use`. Use `--profile` only to override it for a single command:

```bash
swarmcli deploy my-app --profile server-prod
```

## Deploy with Secrets

```bash
swarmcli deploy my-app --with-secrets
```

See [[Secrets-Management]] for secret setup.

## Deploy Output

```
🔍 Checking configurations...
   ✅ Configurations valid

🔄 Syncing repositories...
   ✅ Repositories synced

🔨 Building images...
   ✅ Images built

🚀 Deploying stack...
waiting for services to be ready (timeout: 30s)
  my-app_api: 2/2 (ready)
   ✅ Stack deployed

   ✅ Deploy completed successfully
   ├─ Stack: my-app
   ├─ Services: 3
   └─ Time: 45s
```

## Monitoring After Deploy

```bash
swarmcli ps my-app                          # Stack status
swarmcli logs my-app --service api          # Service logs
swarmcli logs my-app --service api --tail 50  # Last 50 lines
```

## Deploying Multiple Stacks

### Sequentially

```bash
swarmcli deploy backend
swarmcli deploy frontend
swarmcli deploy monitoring
```

### Only Changed Stacks

```bash
swarmcli diff                    # Show changed stacks
swarmcli diff --since HEAD~5     # Changes from last 5 commits
swarmcli apply                   # Deploy changed stacks
```

## Deploy from CI/CD

> The default profile is already set on the server via `swarmcli use`. You do **not** need `--profile` unless you deploy to multiple servers from one runner.

### GitHub Actions

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: swarmcli deploy my-app
```

### GitLab CI

```yaml
deploy:
  stage: deploy
  script:
    - swarmcli deploy my-app
        --service api --branch $CI_COMMIT_BRANCH
```

See [[CI-CD-Integration]] for more patterns.

## Advanced Techniques

### Zero-Downtime Deploy

```yaml
# docker-stack.yml
services:
  api:
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 30s
        failure_action: rollback
        monitor: 60s
        order: start-first
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 30s
```

### Deploy with Custom Variables

```bash
export BUILD_VERSION="1.2.3"
export RUNTIME_FEATURE_FLAG=true
swarmcli deploy my-app
```

### JSON Output for Automation

```bash
swarmcli deploy my-app --json
```

### Clean Old Images After Deploy

```bash
swarmcli deploy my-app --prune
```

## Pre-Deploy Checklist

- [ ] Configuration valid: `swarmcli check my-app`
- [ ] Secrets created: `swarmcli secret check my-app`
- [ ] Resources specified in `resources.yaml`
- [ ] Dry-run successful: `swarmcli deploy my-app --dry-run`
- [ ] Rollback available (deploy history exists)

## Troubleshooting

| Error | Solution |
|-------|---------|
| "timeout waiting for services" | Check logs: `docker service logs my-app_api --tail 50` |
| "build failed" | Try: `swarmcli deploy my-app --force --no-cache` |
| "cannot acquire lock" | Run: `swarmcli lock ls` then `swarmcli lock rm my-app` |
| "image not found" | Rebuild: `swarmcli build my-app --force` |

---

See also: [[Deploy-Flow]], [[Rollback]], [[CLI-Reference]]
