# Profiles

A profile is an isolated configuration for a server or environment.

## Concept

**One repository → multiple servers → full configuration isolation.**

Each server (dev, prod, db) gets its own profile with independent stacks, variables, and resource limits. Secrets are stored separately in `SECRETS_ROOT`.

| Without Profiles | With Profiles |
|------------------|---------------|
| One config for all servers | Isolated configurations |
| Different repositories | One repository |
| Variables via .env | YAML configuration |
| No secret separation | Secrets per server |

## Profile Structure

```
swarmcli/
├── .secrets/                # Secrets (NOT in git!)
│   ├── db_password.txt
│   └── jwt_key.pem
└── profiles/server-dev/
    ├── config.yaml          # Profile settings
    ├── scripts/             # Helper scripts
    └── stacks/              # Application stacks
        ├── globals.yaml     # Global variables
        ├── resources.yaml   # CPU/Memory limits
        ├── endpoints.yaml   # Service address registry
        ├── my-app/
        ├── backend/
        └── frontend/
```

## config.yaml

Main profile configuration:

```yaml
name: server-dev
description: Development server configuration

swarm:
  services_ready_timeout: 30
  keep_images_count: 3

git:
  default_branch: develop
  http_token: ${GIT_HTTP_TOKEN}

retry:
  enabled: true
  max_attempts: 3
  initial_delay: 2
  max_delay: 30
```

## globals.yaml

Global variables exported with `GLOBAL_` prefix to all stacks:

```yaml
TZ: Europe/Moscow
PLATFORM_ENV: development
LOG_LEVEL: DEBUG
DOMAIN: dev.example.com
```

Usage in `docker-stack.yml`:

```yaml
environment:
  - TZ=${GLOBAL_TZ}
  - LOG_LEVEL=${GLOBAL_LOG_LEVEL}
```

## resources.yaml

Centralized CPU/Memory management:

```yaml
stacks:
  my-app:
    api:
      limits:
        cpus: "2.0"
        memory: "2G"
      reservations:
        cpus: "0.5"
        memory: "512M"
    worker:
      limits:
        cpus: "1.0"
        memory: "1G"
```

Resources are injected into `docker-stack.yml` automatically on deploy.

## endpoints.yaml

Service address registry for inter-service communication:

```yaml
endpoints:
  core:
    backend_api:
      host: core-backend-api
      port: 8080
  databases:
    postgres:
      host: postgres-server
      port: 5432
```

Generates `SERVICE_*` variables:

```yaml
runtime:
  env:
    BACKEND_URL: ${SERVICE_CORE_BACKEND_API_URL}
    REDIS_HOST: ${SERVICE_DATABASES_REDIS_HOST}
```

## Working with Profiles

```bash
# List profiles
swarmcli profile ls

# Profile details
swarmcli profile inspect server-dev

# Set default
swarmcli use server-dev

# Show current
swarmcli use --show

# Clear
swarmcli use --clear

# Use specific profile for one command
swarmcli ls --profile server-prod
```

## Dev vs Prod Example

```yaml
# profiles/server-dev/config.yaml
git:
  default_branch: develop

# profiles/server-prod/config.yaml
git:
  default_branch: main
```

```yaml
# profiles/server-dev/stacks/globals.yaml
LOG_LEVEL: DEBUG
PLATFORM_ENV: development

# profiles/server-prod/stacks/globals.yaml
LOG_LEVEL: INFO
PLATFORM_ENV: production
```

```yaml
# profiles/server-dev/stacks/resources.yaml
stacks:
  my-app:
    api:
      limits: { cpus: "1.0", memory: "1G" }

# profiles/server-prod/stacks/resources.yaml
stacks:
  my-app:
    api:
      limits: { cpus: "4.0", memory: "8G" }
```

## Best Practices

1. **Naming:** `server-<role>` (server-dev, server-prod, server-db)
2. **One repo, all profiles** — single source of truth
3. **Secrets outside git** — add `.secrets/` to `.gitignore`
4. **Profile per server** — set `swarmcli use <profile>` on each server

---

**Next:** [[Stacks]]
