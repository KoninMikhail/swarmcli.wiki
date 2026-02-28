# Jinja2 Templating

Generate `docker-stack.yml` from Jinja2 templates with automatic variable substitution.

## Why Use Templates

- **Transparency** — see which variables are used and where they come from
- **Auto-injection** — CI/CD variables automatically flow to all services
- **Validation** — deploy fails if required variables are missing
- **DRY** — common patterns extracted to YAML anchors

## Stack Structure with Templates

```
stacks/my-stack/
├── templates.yaml          # Template configuration
├── templates/              # Jinja2 templates
│   └── docker-stack.j2
├── .build/                 # Generated output (auto, not in git)
│   └── docker-stack.yml
├── variables.yaml
├── services.yaml
├── externals.yaml
└── settings.yaml
```

## Quick Start

### 1. Initialize

```bash
# Converts existing docker-stack.yml to Jinja2 template
swarmcli template init my-stack
```

Creates `templates.yaml`, `templates/docker-stack.j2`, and `.build/` directory.

### 2. Render

```bash
swarmcli template render my-stack
swarmcli template render my-stack --verbose
```

### 3. View Variables

```bash
swarmcli template vars my-stack
```

### 4. Deploy

```bash
# Automatically renders template before deploy
swarmcli deploy my-stack
```

## Variable Sources

Variables loaded in priority order (last wins):

| Priority | Source | Prefix | Example |
|----------|--------|--------|---------|
| 1 (lowest) | `globals.yaml` | `GLOBAL_` | `GLOBAL_TZ` |
| 2 | `endpoints.yaml` | `SERVICE_` | `SERVICE_CORE_BACKEND_URL` |
| 3 | `variables.yaml` | — | `LOG_LEVEL` |
| 4 (highest) | CI/CD env | `DEPLOY_` → stripped | `DEPLOY_DEBUG` → `DEBUG` |

### Special Variables

| Variable | Description |
|----------|-------------|
| `DEPLOY_VARS` | Dict of all DEPLOY_* variables for iteration |
| `TAG_*` | Docker image tags (generated on deploy) |
| `_generated_at` | Generation timestamp |
| `_stack_name` | Stack name |

## templates.yaml Format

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

## Jinja2 Syntax

### Variable Substitution

```yaml
TZ: {{ GLOBAL_TZ }}
LOG_LEVEL: {{ LOG_LEVEL | default('INFO') }}
```

### Auto-inject CI/CD Variables

```yaml
{% if DEPLOY_VARS %}
x-deploy-env: &deploy-env
{%- for key, value in DEPLOY_VARS.items() %}
  {{ key }}: "{{ value }}"
{%- endfor %}
{% else %}
x-deploy-env: &deploy-env {}
{% endif %}

services:
  my-service:
    environment:
      <<: [*common-env, *deploy-env]
```

### Conditionals

```yaml
{% if TRAEFIK_ENABLED == 'true' %}
      labels:
        - traefik.enable=true
        - traefik.http.routers.my-service.rule=Host(`{{ PUBLIC_HOST }}`)
{% endif %}
```

## Migrating an Existing Stack

1. Run `swarmcli template init my-stack`
2. Check `templates/docker-stack.j2` — `${VAR}` converted to `{{ VAR }}`
3. Remove original `docker-stack.yml` (optional)
4. Add `required_vars` to `templates.yaml`
5. Test: `swarmcli template render my-stack --verbose`

## CI/CD Integration

```yaml
# .gitlab-ci.yml
deploy:
  variables:
    DEPLOY_FEATURE_FLAG: "enabled"
    DEPLOY_API_KEY: "$SECRET_API_KEY"
  script:
    - swarmcli deploy my-stack
```

All `DEPLOY_*` variables are automatically available as `{{ FEATURE_FLAG }}` (prefix stripped).

## Debugging

```bash
# View generated file
swarmcli template render my-stack
cat stacks/my-stack/.build/docker-stack.yml

# View all variables
swarmcli template vars my-stack
```

### "Missing required variables" Error

Ensure the variable is exported or available from one of the configured sources in `templates.yaml`.

---

See also: [[Stacks]], [[Configuration-Files]], [[Environment-Variables]]
