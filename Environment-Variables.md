# Environment Variables

SwarmCLI environment variables reference.

## System Variables

### Paths

| Variable | Default | Description |
|----------|---------|-------------|
| `PLATFORM_ROOT` | auto | SwarmCLI project root |
| `SECRETS_ROOT` | from `.swarmcli.yaml` | Directory for secret files |
| `LOCKS_DIR` | from `.swarmcli.yaml` | Directory for deployment locks |

> `SECRETS_ROOT` is read **only** from `.swarmcli.yaml` (`paths.secrets`) and cannot be overridden via environment variables for security.

### Timeouts

| Variable | Default | Description |
|----------|---------|-------------|
| `TIMEOUT_SECONDS` | 900 | General operation timeout (sec) |
| `LOCK_TIMEOUT` | 3600 | Lock timeout (sec) |
| `SERVICES_READY_TIMEOUT` | 30 | Service readiness timeout (sec) |
| `BUILD_TIMEOUT` | 900 | Docker build timeout (sec) |
| `GRACEFUL_SHUTDOWN_TIMEOUT` | 10 | Wait before SIGKILL (sec) |

### Retry

| Variable | Default | Description |
|----------|---------|-------------|
| `RETRY_ENABLED` | 1 | Enable retry (1/0) |
| `RETRY_MAX_ATTEMPTS` | 3 | Max attempts |
| `RETRY_INITIAL_DELAY` | 2 | Initial delay (sec) |
| `RETRY_MAX_DELAY` | 30 | Max delay (sec) |

### Docker

| Variable | Default | Description |
|----------|---------|-------------|
| `KEEP_IMAGES_COUNT` | 10 | Image versions to keep |
| `DEFAULT_BRANCH` | main | Default git branch |
| `DOCKER_BUILDKIT` | 1 | Use BuildKit |

### Output

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG_FORMAT` | text | Log format (text/json) |
| `NO_COLOR` | — | Disable colored output |
| `VERBOSE` | 0 | Verbose output |
| `QUIET` | 0 | Minimal output |
| `PROGRESS_MODE` | — | `ci` for CI-optimized output |

## Generated Variables

### TAG_*

Image tags for `type: git` services, generated automatically:

```
TAG_<SERVICE> = <profile>-<commit_sha>
```

```bash
TAG_API=server-dev-abc1234
TAG_WORKER=server-dev-abc1234
```

Service names are uppercased, hyphens become underscores:
- `api` → `TAG_API`
- `user-service` → `TAG_USER_SERVICE`

Usage in `docker-stack.yml`:

```yaml
services:
  api:
    image: local/api:${TAG_API}
```

### GLOBAL_*

From `globals.yaml`, exported with `GLOBAL_` prefix:

```yaml
# globals.yaml
TZ: Europe/Moscow
LOG_LEVEL: DEBUG
```

```bash
GLOBAL_TZ=Europe/Moscow
GLOBAL_LOG_LEVEL=DEBUG
```

### SERVICE_*

From `endpoints.yaml`:

```yaml
# endpoints.yaml
endpoints:
  core:
    api:
      host: my-api
      port: 8080
```

```bash
SERVICE_CORE_API_HOST=my-api
SERVICE_CORE_API_PORT=8080
SERVICE_CORE_API_URL=http://my-api:8080
```

### BUILD_* and RUNTIME_*

From `variables.yaml`:

```yaml
build:
  NODE_ENV: production

runtime:
  env:
    LOG_LEVEL: info
```

- `BUILD_NODE_ENV=production` — for `docker build --build-arg`
- `LOG_LEVEL=info` — injected into service environment

## CI/CD Variables

### Recognized CI Variables

| Variable | Description |
|----------|-------------|
| `CI_COMMIT_SHA` | Commit SHA (GitLab CI) |
| `COMMIT_SHA` | Commit SHA (alternative) |
| `CI_PROJECT_NAME` | Project name |
| `CI_ENVIRONMENT_NAME` | Environment name |
| `GIT_HTTP_TOKEN` | Token for HTTPS Git |

### CI Variable Prefixes

| Prefix | Purpose | Example |
|--------|---------|---------|
| `COMMON_*` | Build + deploy | `COMMON_TZ: Europe/Moscow` |
| `BUILD_*` | Build args | `BUILD_NODE_ENV: production` |
| `DEPLOY_*` | Runtime env | `DEPLOY_LOG_LEVEL: info` |
| `RUNTIME_*` | Runtime env (Jinja2) | `RUNTIME_FEATURE_FLAG: true` |

`DEPLOY_*` and `RUNTIME_*` prefixes are stripped when injected into containers:
- `DEPLOY_LOG_LEVEL=info` → `LOG_LEVEL=info`
- `RUNTIME_FEATURE_FLAG=true` → available as `{{ FEATURE_FLAG }}` in Jinja2

## Profile Variables

Set automatically when loading a profile:

| Variable | Description |
|----------|-------------|
| `ACTIVE_PROFILE` | Active profile name |
| `PROFILE_DIR` | Profile directory path |
| `PROFILE_STACKS_DIR` | Stacks directory path |
| `PROFILE_NAME` | Name from config.yaml |
| `PROFILE_DESCRIPTION` | Description from config.yaml |

## Priority Order

1. Command line flags (`--branch`, `--commit`)
2. Environment variables (`CI_COMMIT_SHA`)
3. Profile configuration (`config.yaml`)
4. Default values

---

See also: [[Configuration-Files]], [[Profiles]], [[CI-CD-Integration]]
