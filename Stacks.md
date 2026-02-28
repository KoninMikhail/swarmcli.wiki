# Stacks

A stack is an application or microservice with its own deployment configuration.

## Concept

A **profile** contains **stacks**, and each stack contains **services**.

```
Profile: server-dev
├── Stack: my-app        → api, worker, redis
├── Stack: frontend      → nginx, app
└── Stack: monitoring    → prometheus, grafana
```

## Stack Structure

```
stacks/my-app/
├── docker-stack.yml     # Docker Compose for Swarm (or templates/)
├── services.yaml        # Service descriptions
├── variables.yaml       # Build/deploy variables
├── externals.yaml       # Required secrets and configs
├── settings.yaml        # Stack settings
├── templates.yaml       # Jinja2 template config (optional)
├── templates/           # Jinja2 templates (optional)
│   └── docker-stack.j2
├── hooks/
│   ├── pre-deploy.sh    # Runs BEFORE deploy
│   └── post-deploy.sh   # Runs AFTER deploy
├── config/              # Configs (optional)
├── .build/              # Generated files (auto, not in git)
├── .deploy/             # Deploy history (auto, not in git)
└── .repos/              # Service repos (auto, not in git)
```

## Configuration Files

### docker-stack.yml

Standard Docker Compose file for Swarm:

```yaml
services:
  api:
    image: local/api:${TAG_API}
    ports:
      - "8080:8080"
    environment:
      - TZ=${GLOBAL_TZ}
      - DATABASE_PASSWORD_FILE=/run/secrets/db_password
    secrets:
      - db_password
    networks:
      - backend
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s

networks:
  backend:
    driver: overlay

secrets:
  db_password:
    external: true
```

### services.yaml

Defines services in the stack (see [[Services]] for details):

```yaml
services:
  api:
    type: git
    repo: git@github.com:your-org/api.git
    default_branch: develop
    build:
      context: .
      dockerfile: Dockerfile
    image: local/api
    meta:
      group: backend
      name: API Service

  redis:
    type: registry
    image: redis:7-alpine
    meta:
      group: cache
```

### variables.yaml

Build and runtime variables:

```yaml
common:
  APP_VERSION: "1.0.0"

build:
  NODE_ENV: production

runtime:
  env:
    LOG_LEVEL: info
    API_URL: ${SERVICE_CORE_BACKEND_API_URL}
```

### externals.yaml

Required secrets:

```yaml
secrets:
  - db_password
  - jwt_private_key
```

SwarmCLI verifies all secrets exist before deploy.

### settings.yaml

Stack-specific settings (overrides profile):

```yaml
services_ready_timeout: 60
diagnostics_logs_tail: 50
```

## Hooks

### pre-deploy.sh

Runs **before** `docker stack deploy`:

```bash
#!/usr/bin/env bash
set -eo pipefail
STACK="${1:-unknown}"
echo "Pre-deploy: $STACK"
```

### post-deploy.sh

Runs **after** successful deploy:

```bash
#!/usr/bin/env bash
set -eo pipefail
STACK="${1:-unknown}"
curl -X POST https://hooks.example.com/deploy \
  -d "{\"stack\":\"$STACK\",\"status\":\"success\"}"
```

Available variables in hooks: `$STACK`, `$SWARM_PROFILE`, all `TAG_*`, `GLOBAL_*`, and `runtime.env` variables.

## Image Tags

SwarmCLI generates tags for `type: git` services:

```
TAG_<SERVICE> = <profile>-<commit_sha>
```

Example:
```bash
TAG_API=server-dev-abc1234
```

Usage in `docker-stack.yml`:
```yaml
services:
  api:
    image: local/api:${TAG_API}
```

## Stack Commands

```bash
swarmcli ls                                # List stacks
swarmcli ps my-app                         # Stack status
swarmcli inspect my-app                    # Detailed info
swarmcli check my-app                      # Validate configuration
swarmcli deploy my-app                     # Deploy
swarmcli deploy my-app --service api       # Deploy specific service
swarmcli deploy my-app --branch feature/x  # Deploy from branch
swarmcli rollback my-app                   # Rollback
swarmcli down my-app                       # Remove from Swarm
swarmcli logs my-app --service api         # View logs
```

## Best Practices

1. **One stack = one application** — keep stacks focused
2. **Related services together** — API + worker + scheduler in one stack
3. **External dependencies separate** — Redis, RabbitMQ in their own stack
4. **Use hooks for migrations** — database migrations in `pre-deploy.sh`

---

**Next:** [[Services]]
