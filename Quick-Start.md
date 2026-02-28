# Quick Start

Deploy a test application in 5 minutes.

## Prerequisites

SwarmCLI requires `.swarmcli.yaml` and an active profile to function. The easiest way to set this up is via `install.sh`:

```bash
git clone https://github.com/KoninMikhail/swarmcli.git /opt/swarmcli
cd /opt/swarmcli
./install.sh
```

The installer creates `.swarmcli.yaml` (git token, secrets path, locks), sets up the `swarmcli` command, and optionally selects a default profile.

> Without `.swarmcli.yaml` the CLI will not start. See [[Installation]] for manual setup if you prefer not to use the script.

After installation, ensure you have a profile and it's selected:

```bash
# Create a profile if none exist
swarmcli create
# Select: Profile (server configuration)

# Set as default
swarmcli use <profile-name>

# Verify
swarmcli system health
swarmcli profile ls
```

## What We'll Do

1. Create a simple stack with Nginx
2. Deploy it
3. Verify status
4. Remove it

## Step 1: Create the Stack

### Option A: Via Wizard (recommended)

```bash
swarmcli create
```

The wizard creates a stack skeleton with correct structure:

```
✦ Create New Stack

  Select profile: server-dev
  Stack name: hello-world

  ✅ Stack created: profiles/server-dev/stacks/hello-world
```

Then edit the generated files:

**services.yaml:**

```yaml
services:
  web:
    type: registry
    image: nginx:alpine
    meta:
      group: demo
      name: Hello World Web
```

**docker-stack.yml:**

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    environment:
      - TZ=${GLOBAL_TZ:-UTC}
    deploy:
      replicas: 1
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

networks:
  default:
    driver: overlay
```

### Option B: Manual

```bash
cd /opt/swarmcli/profiles/server-dev/stacks
mkdir -p hello-world/hooks
cd hello-world
```

Create the same `services.yaml` and `docker-stack.yml` files as above, plus:

**settings.yaml:**

```yaml
services_ready_timeout: 30
diagnostics_logs_tail: 20
```

**externals.yaml:**

```yaml
secrets: []
```

### Final Structure

```
hello-world/
├── docker-stack.yml
├── services.yaml
├── settings.yaml
├── variables.yaml
├── externals.yaml
└── hooks/
    ├── pre-deploy.sh
    └── post-deploy.sh
```

## Step 2: Deploy

```bash
cd /opt/swarmcli
swarmcli deploy hello-world
```

Expected output:

```
🔍 Checking configurations...
   ✅ Configurations valid

🔄 Syncing repositories...
   ✅ Repositories synced

🚀 Deploying stack...
   ✅ Stack deployed

   ✅ Deploy completed successfully
   ├─ Stack: hello-world
   ├─ Services: 1
   └─ Time: 5s
```

## Step 3: Verify

```bash
swarmcli ps hello-world
```

```
Stack: hello-world

  Service          │ Replicas │ Image          │ Ports
  ─────────────────┼──────────┼────────────────┼──────────
  hello-world_web  │ 1/1      │ nginx:alpine   │ *:8080->80/tcp
```

Open `http://your-server:8080` in a browser — you'll see the Nginx welcome page.

```bash
swarmcli logs hello-world --service web --tail 10
```

## Step 4: Clean Up

```bash
swarmcli down hello-world
```

## Next Steps

### Create Your Own Stack

See [[Create-Stack]] for the full guide on creating stacks with your own services.

```yaml
# services.yaml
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
```

### Add Secrets

```bash
swarmcli secret create db_password
```

See [[Secrets-Management]] for details.

### Use Jinja2 Templates

```bash
swarmcli template init hello-world
```

See [[Jinja2-Templating]] for details.

### Set Up CI/CD

See [[CI-CD-Integration]].

## Useful Commands

```bash
swarmcli ps                              # Status of all stacks
swarmcli ls                              # List stacks
swarmcli inspect hello-world             # Stack details
swarmcli check hello-world               # Validate configuration
swarmcli rollback hello-world            # Rollback to previous version
swarmcli deploy hello-world --dry-run    # Preview without execution
```

---

**Next:** [[Profiles]] — understand profile-based architecture
