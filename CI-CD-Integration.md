# CI/CD Integration

SwarmCLI works with GitLab CI, GitHub Actions, and any shell-based runner. One CLI call replaces pages of pipeline config.

> **Note:** The default profile is already configured on the server via `swarmcli use <profile>` during installation. You do **not** need `--profile` in CI/CD commands unless you deploy to multiple servers from a single runner. See [Multi-server pipelines](#multi-server-pipelines) below.

## GitHub Actions

```yaml
# .github/workflows/deploy.yml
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

## GitLab CI

### Option 1: Direct CLI Call (recommended)

```yaml
stages:
  - deploy

deploy:
  stage: deploy
  script:
    - swarmcli deploy "$STACK_NAME"
  variables:
    STACK_NAME: "my-app"
  when: manual
```

### Option 2: Remote Execution (SSH)

```yaml
deploy:production:
  stage: deploy
  script:
    - ssh deploy@$DEPLOY_SERVER "swarmcli deploy $CI_PROJECT_NAME --branch $CI_COMMIT_REF_NAME"
  environment:
    name: production
  only:
    - main
```

### Option 3: Local Runner on Server

```yaml
deploy:production:
  stage: deploy
  tags:
    - swarm-prod
  script:
    - swarmcli deploy $CI_PROJECT_NAME --branch $CI_COMMIT_REF_NAME
  environment:
    name: production
  only:
    - main
```

## CI/CD Variable Prefixes

SwarmCLI recognizes variables with these prefixes:

| Prefix | Purpose | Example |
|--------|---------|---------|
| `COMMON_*` | Common variables (build + deploy) | `COMMON_TZ: Europe/Moscow` |
| `BUILD_*` | Build arguments (`--build-arg`) | `BUILD_NODE_ENV: production` |
| `DEPLOY_*` | Runtime environment variables | `DEPLOY_LOG_LEVEL: info` |

### Automatic DEPLOY_* Injection

Variables with `DEPLOY_*` prefix are automatically added to the `environment:` section of each service:

1. CI passes `DEPLOY_NEW_FEATURE=true`
2. SwarmCLI adds `NEW_FEATURE: true` to all services
3. Variable is available inside containers

Rules:
- `DEPLOY_` prefix is removed in the container
- Existing variables in `docker-stack.yml` are not overwritten

## Pipeline Patterns

### Manual Deploy (recommended for start)

```yaml
deploy:
  script:
    - swarmcli deploy "$STACK_NAME"
  when: manual
```

### Feature Branches

```yaml
deploy:dev:
  script:
    - swarmcli deploy "$STACK_NAME" --branch "$CI_COMMIT_REF_NAME"
  rules:
    - if: $CI_COMMIT_BRANCH != $CI_DEFAULT_BRANCH

deploy:prod:
  script:
    - swarmcli deploy "$STACK_NAME"
  when: manual
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

### Release Branches with Staging

```yaml
deploy:staging:
  script:
    - swarmcli deploy "$STACK_NAME"
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^release\//

deploy:prod:
  script:
    - swarmcli deploy "$STACK_NAME"
  when: manual
  rules:
    - if: $CI_COMMIT_TAG
```

### Multi-server Pipelines

If the CI runner deploys to **multiple servers**, use `--profile` to specify the target:

```yaml
deploy:dev:
  script:
    - swarmcli deploy "$STACK_NAME" --profile server-dev --branch "$CI_COMMIT_REF_NAME"
  rules:
    - if: $CI_COMMIT_BRANCH != $CI_DEFAULT_BRANCH

deploy:staging:
  script:
    - swarmcli deploy "$STACK_NAME" --profile server-staging
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^release\//

deploy:prod:
  script:
    - swarmcli deploy "$STACK_NAME" --profile server-prod
  when: manual
```

## Required CI/CD Variables

| Variable | Description |
|----------|-------------|
| `STACK_NAME` | Stack name in SwarmCLI |
| `DEV_SERVER` | Dev server address |
| `PROD_SERVER` | Prod server address |
| `SSH_PRIVATE_KEY` | SSH key for connection |

### Optional

| Variable | Description |
|----------|-------------|
| `DEPLOY_USER` | SSH user (default: `deploy`) |
| `DEPLOY_FLAGS` | Additional deploy flags |
| `SLACK_WEBHOOK_URL` | Slack notifications |
| `TELEGRAM_BOT_TOKEN` | Telegram notifications |

## Server Setup for CI/CD

### 1. Create deploy user

```bash
sudo useradd -m -s /bin/bash deploy
sudo usermod -aG docker deploy
```

### 2. Configure SSH key

```bash
ssh-keygen -t ed25519 -C "ci-deploy" -f ~/.ssh/ci-deploy
ssh-copy-id -i ~/.ssh/ci-deploy.pub deploy@DEPLOY_HOST
```

Add private key to CI/CD variables (name: `SSH_PRIVATE_KEY`, type: File, protected: Yes for prod).

### 3. Install SwarmCLI on server

```bash
git clone https://github.com/KoninMikhail/swarmcli.git /opt/swarmcli
cd /opt/swarmcli && ./install.sh
swarmcli use server-prod
```

## Progress Mode (CI-optimized output)

In GitLab CI, `PROGRESS_MODE=ci` is automatically enabled:

```
🔨 Build images
   [  5s] api: #3 [internal] load build definition
   [ 45s] api: building...
   ✓ api built in 127s

╔════════════════════════════════════════╗
║       DEPLOYMENT SUCCESSFUL            ║
╚════════════════════════════════════════╝
  Stack:    my-app
  Services: 3 deployed
  Total:    469s
```

Enable manually: `PROGRESS_MODE=ci swarmcli deploy my-app`

## Troubleshooting

| Issue | Solution |
|-------|---------|
| "Permission denied" on SSH | Check SSH key completeness and `authorized_keys` |
| "Stack not found" | Verify stack exists: `ssh deploy@server swarmcli ls` |
| Deploy timeout | Increase job timeout: `timeout: 45m` |

---

See also: [[Deploy-Flow]], [[CLI-Reference]], [[Troubleshooting]]
