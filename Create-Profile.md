# Create Profile

Step-by-step guide for creating a new server profile.

## When to Create a Profile

- New server (dev, staging, prod)
- Separate infrastructure (database server, ML server)
- Isolated environment with different settings

## Method 1: Via Wizard (Recommended)

```bash
swarmcli create
# Select: Profile (server configuration)
# Follow prompts
```

Then set it as default:

```bash
swarmcli use my-new-server
```

## Method 2: Copy Existing

```bash
cp -r profiles/server-dev profiles/my-new-server
nano profiles/my-new-server/config.yaml
```

## Method 3: From Scratch

```bash
mkdir -p profiles/my-new-server/{stacks,scripts}
```

Create `config.yaml`:

```yaml
name: my-new-server
description: My new server configuration

swarm:
  services_ready_timeout: 30
  keep_images_count: 3

git:
  default_branch: main

retry:
  enabled: true
  max_attempts: 3
  initial_delay: 2
  max_delay: 30
```

## Profile Structure

```
profiles/my-new-server/
├── config.yaml          # Profile settings (required)
├── scripts/             # Helper scripts
└── stacks/              # Application stacks
    ├── globals.yaml     # Global variables
    ├── resources.yaml   # CPU/Memory limits
    ├── endpoints.yaml   # Service registry
    └── my-app/          # Stack directory
```

## config.yaml — Minimal vs Full

**Minimal:**

```yaml
name: my-new-server
description: Server description

swarm:
  services_ready_timeout: 30

git:
  default_branch: main
```

**Full:**

```yaml
name: my-new-server
description: Production server for main application

swarm:
  services_ready_timeout: 60
  keep_images_count: 5

git:
  default_branch: main
  http_token: ${GIT_HTTP_TOKEN}

retry:
  enabled: true
  max_attempts: 3
  initial_delay: 2
  max_delay: 30
```

## Global Files

### globals.yaml

Variables exported with `GLOBAL_` prefix to all stacks:

```yaml
TZ: Europe/Moscow
PLATFORM_ENV: production
LOG_LEVEL: INFO
DOMAIN: app.example.com
```

### resources.yaml

Centralized CPU/Memory limits:

```yaml
stacks:
  my-app:
    api:
      limits:
        cpus: "4.0"
        memory: "4G"
      reservations:
        cpus: "1.0"
        memory: "1G"
```

See [[Resource-Management]] for details.

### endpoints.yaml

Service address registry:

```yaml
endpoints:
  core:
    api:
      host: my-app-api
      port: 8080
  databases:
    postgres:
      host: postgres-server
      port: 5432
```

## Activating Profile

```bash
swarmcli use my-new-server
swarmcli use --show               # Verify
swarmcli ls --profile my-new-server  # Or via flag
```

## Verifying

```bash
swarmcli profile inspect my-new-server
swarmcli system health
swarmcli ls
```

## Best Practices

1. **Naming:** `server-<role>` (server-dev, server-prod, server-db)
2. **One profile per server** — set `swarmcli use <profile>` on each server
3. **Secrets outside git** — stored in `SECRETS_ROOT`, not in profiles
4. **Different globals per environment:**

```yaml
# server-dev: LOG_LEVEL: DEBUG
# server-prod: LOG_LEVEL: WARN
```

---

**Next:** [[Create-Stack]]
