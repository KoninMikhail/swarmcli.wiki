# Configuration Files

Reference for all SwarmCLI YAML configuration files.

## File Hierarchy

```
<swarmcli_root>/
├── .swarmcli.yaml           # Instance-level config
├── .secrets/                # Secret files (SECRETS_ROOT)
└── profiles/<profile>/
    ├── config.yaml          # Profile settings
    └── stacks/
        ├── globals.yaml     # Global variables
        ├── resources.yaml   # CPU/Memory resources
        ├── endpoints.yaml   # Service address registry
        └── <stack>/
            ├── docker-stack.yml  # Docker Compose for Swarm
            ├── services.yaml     # Service definitions
            ├── variables.yaml    # Stack variables
            ├── externals.yaml    # Required secrets
            ├── settings.yaml     # Stack settings
            ├── templates.yaml    # Jinja2 config (optional)
            └── hooks/
                ├── pre-deploy.sh
                └── post-deploy.sh
```

---

## .swarmcli.yaml

Instance-level configuration in the project root:

```yaml
state:
  default_profile: server-dev

paths:
  secrets: .secrets
  locks: .locks

operations:
  log_format: text
  timeout: 900
  lock_timeout: 3600

git:
  auth:
    http_token: "your-token-here"
    http_user: null
    http_password: null
```

Manage via CLI:

```bash
swarmcli system config set git.auth.http_token "token"
swarmcli system config get state.default_profile
```

> Add `.swarmcli.yaml` to `.gitignore` if it contains tokens.

---

## config.yaml (Profile)

Profile settings:

```yaml
name: server-dev
description: Development server configuration

swarm:
  services_ready_timeout: 30    # Service readiness timeout (sec)
  keep_images_count: 3          # Image versions to keep

git:
  default_branch: develop       # Default branch
  http_token: ${GIT_HTTP_TOKEN} # Token for HTTPS

retry:
  enabled: true
  max_attempts: 3
  initial_delay: 2              # Initial delay (sec)
  max_delay: 30                 # Maximum delay (sec)
```

---

## globals.yaml (Profile)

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

---

## resources.yaml (Profile)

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

Injected into `docker-stack.yml` automatically on deploy:

```yaml
deploy:
  resources:
    limits:
      cpus: "2.0"
      memory: "2G"
    reservations:
      cpus: "0.5"
      memory: "512M"
```

---

## endpoints.yaml (Profile)

Service address registry for inter-service communication:

```yaml
endpoints:
  core:
    backend_api:
      host: core-backend-api
      port: 8080
      description: "Backend REST API"
  databases:
    postgres:
      host: postgres-server
      port: 5432
    redis:
      host: redis-server
      port: 6379
```

Generates variables:

```bash
SERVICE_CORE_BACKEND_API_HOST=core-backend-api
SERVICE_CORE_BACKEND_API_PORT=8080
SERVICE_CORE_BACKEND_API_URL=http://core-backend-api:8080
SERVICE_DATABASES_POSTGRES_HOST=postgres-server
```

---

## services.yaml (Stack)

Service definitions:

```yaml
services:
  api:
    type: git                        # git | registry | none
    repo: git@github.com:org/api.git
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

  redis:
    type: registry
    image: redis:7-alpine
    meta:
      group: cache

  worker:
    type: none
    meta:
      group: backend
      name: Background Worker
```

See [[Services]] for detailed type descriptions.

---

## variables.yaml (Stack)

Build and runtime variables:

```yaml
common:
  APP_VERSION: "1.0.0"

build:
  NODE_ENV: production
  NPM_TOKEN: ${NPM_TOKEN}

runtime:
  env:
    LOG_LEVEL: info
    API_URL: ${SERVICE_CORE_BACKEND_API_URL}
    REDIS_HOST: ${SERVICE_DATABASES_REDIS_HOST}
```

| Section | Purpose | Where used |
|---------|---------|-----------|
| `common` | Shared variables | Both build and runtime |
| `build` | Build arguments | `docker build --build-arg` |
| `runtime.env` | Container environment | Injected into services |

---

## externals.yaml (Stack)

Required secrets and configs:

```yaml
secrets:
  - db_password
  - jwt_private_key
  - api_key
```

SwarmCLI verifies all listed secrets exist before deploy.

---

## settings.yaml (Stack)

Stack-specific settings (overrides profile defaults):

```yaml
services_ready_timeout: 60      # Override profile timeout
build_timeout: 900              # Build timeout (sec)
diagnostics_logs_tail: 50       # Log lines in diagnostics
```

---

## templates.yaml (Stack, optional)

Jinja2 templating configuration:

```yaml
engine: jinja2

templates:
  docker-stack:
    source: templates/docker-stack.j2
    output: .build/docker-stack.yml

variable_sources:
  - globals
  - endpoints
  - variables
  - environment

required_vars:
  - GLOBAL_TZ
  - TAG_MY_SERVICE
```

See [[Jinja2-Templating]] for details.

---

## Variable Syntax in YAML

```yaml
value: ${VAR_NAME}             # From environment
value: ${VAR_NAME:-default}    # With default value
```

## Validation

```bash
swarmcli check my-app          # Validate stack config
swarmcli registry check        # Validate SERVICE_* references
```

---

See also: [[Profiles]], [[Stacks]], [[Environment-Variables]]
