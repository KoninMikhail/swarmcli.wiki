# Create Stack

Step-by-step guide for creating a new application stack.

## Stack Structure

```
stacks/my-app/
├── docker-stack.yml     # Docker Compose for Swarm
├── services.yaml        # Service definitions
├── variables.yaml       # Build/deploy variables
├── externals.yaml       # Required secrets
├── settings.yaml        # Stack settings
├── templates.yaml       # Jinja2 config (optional)
├── templates/           # Jinja2 templates (optional)
│   └── docker-stack.j2
└── hooks/
    ├── pre-deploy.sh    # Runs BEFORE deploy
    └── post-deploy.sh   # Runs AFTER deploy
```

## Option A: Via Wizard (Recommended)

```bash
swarmcli create
# Select: Stack
# Choose profile, enter stack name
# Wizard creates all files with documenting comments
```

Then edit the generated files — fill in your services and configuration.

## Option B: Manual

### Step 1: Create Structure

```bash
cd /opt/swarmcli/profiles/server-dev/stacks
mkdir -p my-app/hooks
cd my-app
```

### Step 2: services.yaml

Each service needs a `type`: `git` (built from source), `registry` (pre-built image), or `none` (derived service).

```yaml
services:
  api:
    type: git
    repo: https://github.com/your-org/api.git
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

See [[Services]] for type details.

### Step 3: docker-stack.yml

For `type: git` services, use `TAG_*` variables (auto-generated from service name, uppercased, hyphens become underscores):

```yaml
services:
  api:
    image: local/api:${TAG_API}
    ports:
      - "8080:8080"
    environment:
      - TZ=${GLOBAL_TZ}
      - LOG_LEVEL=${DEPLOY_LOG_LEVEL}
    networks:
      - backend
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s

  redis:
    image: redis:7-alpine
    networks:
      - backend

networks:
  backend:
    driver: overlay
```

### Step 4: variables.yaml

```yaml
build:
  NODE_ENV: production

runtime:
  env:
    LOG_LEVEL: info
    API_VERSION: "1.0.0"
```

### Step 5: settings.yaml

```yaml
services_ready_timeout: 45
diagnostics_logs_tail: 30
```

### Step 6: externals.yaml

```yaml
secrets: []
```

If secrets needed:

```yaml
secrets:
  - db_password
  - api_key
```

### Step 7: Hooks

**hooks/pre-deploy.sh:**

```bash
#!/usr/bin/env bash
set -eo pipefail
echo "Pre-deploy: $STACK"
```

**hooks/post-deploy.sh:**

```bash
#!/usr/bin/env bash
set -eo pipefail
echo "Post-deploy: $STACK"
```

```bash
chmod +x hooks/*.sh
```

## Validate and Deploy

```bash
cd /opt/swarmcli

swarmcli check my-app              # Validate
swarmcli deploy my-app --dry-run   # Preview
swarmcli deploy my-app             # Deploy
```

## Stack Examples

### Simple (Registry Only)

```yaml
# services.yaml
services:
  nginx:
    type: registry
    image: nginx:alpine
    meta:
      group: frontend
```

```yaml
# docker-stack.yml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
```

### Microservice with Database

```yaml
# services.yaml
services:
  api:
    type: git
    repo: https://github.com/your-org/api.git
    image: local/api
  postgres:
    type: registry
    image: postgres:15
```

### Multi-Service (API + Worker)

Use `type: none` for services sharing the same image:

```yaml
# services.yaml
services:
  api:
    type: git
    repo: https://github.com/your-org/backend.git
    image: local/backend
  worker:
    type: none
  redis:
    type: registry
    image: redis:7-alpine
```

```yaml
# docker-stack.yml
services:
  api:
    image: local/backend:${TAG_API}
    command: ["./app", "serve"]
  worker:
    image: local/backend:${TAG_API}
    command: ["./app", "worker"]
  redis:
    image: redis:7-alpine
```

## Using Jinja2 Templates

For complex stacks with variable substitution and resource injection:

```bash
swarmcli template init my-app
```

See [[Jinja2-Templating]] for details.

## Checklist

- [ ] Stack directory created
- [ ] `services.yaml` with service definitions
- [ ] `docker-stack.yml` with Swarm config
- [ ] `variables.yaml` with variables
- [ ] `settings.yaml` with timeouts
- [ ] `externals.yaml` (even if empty)
- [ ] Hooks executable (`chmod +x`)
- [ ] `swarmcli check` passes

---

**Next:** [[Deployment-Guide]]
