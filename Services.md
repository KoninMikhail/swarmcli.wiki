# Services

A service is a stack component that runs as a Docker container.

## Service Types

SwarmCLI supports three service types:

| Type | Description | What CLI Does |
|------|-------------|---------------|
| `git` | Build from Git repository | clone → build → push → deploy |
| `registry` | Public/private Docker Registry | deploy (no build) |
| `none` | Reuses image from a `git` service | deploy (no sync, no build) |

### Internal Service (type: git)

Service built from a Git repository:

```yaml
services:
  api:
    type: git
    repo: git@github.com:your-org/api.git
    default_branch: develop
    build:
      context: .
      dockerfile: Dockerfile
      build_args:
        NODE_ENV: production
    image: local/api
    meta:
      group: backend
      name: API Service
```

Supports SSH (`git@...`) and HTTPS (`https://...`) URLs. Public repos work without authentication.

### External Service (type: registry)

Service from Docker Hub or a private registry:

```yaml
services:
  redis:
    type: registry
    image: redis:7-alpine
    meta:
      group: cache
```

### Derived Service (type: none)

Reuses an image built by another `git` service. Useful when the same codebase runs with different commands:

```yaml
services:
  api:
    type: git
    repo: git@github.com:your-org/backend.git
    build:
      context: .
      dockerfile: Dockerfile
    image: local/backend
    meta:
      group: core

  worker:
    type: none
    meta:
      group: core
      name: Background Worker

  scheduler:
    type: none
    meta:
      group: core
      name: Task Scheduler
```

In `docker-stack.yml`, derived services reference the same image:

```yaml
services:
  api:
    image: local/backend:${TAG_API}
    command: ["./app", "serve"]
  worker:
    image: local/backend:${TAG_API}
    command: ["./app", "worker"]
  scheduler:
    image: local/backend:${TAG_API}
    command: ["./app", "scheduler"]
```

## services.yaml Fields

### Common Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `git` / `registry` / `none` | Yes | Service type |
| `image` | string | No (not for `none`) | Docker image name |
| `meta.group` | string | No | Group for Dozzle labels |
| `meta.name` | string | No | Display name |

### Fields for type: git

| Field | Type | Description |
|-------|------|-------------|
| `repo` | string | Git repository URL |
| `default_branch` | string | Default branch |
| `build.context` | string | Build context (default: `.`) |
| `build.dockerfile` | string | Dockerfile path (default: `Dockerfile`) |
| `build.build_args` | map | Build arguments |

## Image Tags

For `type: git` services, SwarmCLI generates:

```
TAG_<SERVICE> = <profile>-<commit_sha>
```

Service names are uppercased and hyphens become underscores:

```bash
TAG_API=server-dev-abc1234            # service: api
TAG_USER_SERVICE=server-dev-abc1234   # service: user-service
```

> `TAG_*` variables are only generated for `type: git`. Registry and none services don't get tag variables.

## Use Cases

### Monorepo — One Repo, Multiple Images

```yaml
services:
  api:
    type: git
    repo: https://github.com/your-org/monorepo.git
    build:
      context: ./services/api
    image: local/api

  worker:
    type: git
    repo: https://github.com/your-org/monorepo.git
    build:
      context: ./services/worker
    image: local/worker
```

### Your App + Public Images

```yaml
services:
  api:
    type: git
    repo: git@github.com:your-org/api.git
    image: local/api

  redis:
    type: registry
    image: redis:7-alpine

  postgres:
    type: registry
    image: postgres:15
```

### Branch Override

```bash
# One service from feature branch
swarmcli deploy my-app --service api --branch feature/new-api

# Multiple services from different branches
swarmcli deploy my-app \
  --service api --branch feature/auth \
  --service worker --branch hotfix/fix
```

## Dozzle Labels

SwarmCLI auto-generates [Dozzle](https://github.com/amir20/dozzle) labels from `meta`:

```yaml
meta:
  group: backend        # → dev.dozzle.group: backend
  name: API Service     # → dev.dozzle.name: API Service
```

## Validation

```bash
swarmcli check my-app
```

Checks: required fields, valid type, repository accessibility.

---

**Next:** [[Deploy-Flow]]
