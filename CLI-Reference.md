# CLI Reference

Complete SwarmCLI command reference.

## Syntax

```bash
swarmcli [global-flags] <command> [subcommand] [args] [flags]
```

## Global Flags

| Flag | Description |
|------|-------------|
| `--profile <name>` | Override default profile (optional — uses saved default from `.swarmcli.yaml` if omitted) |
| `--json` | JSON output for automation |
| `--quiet` | Suppress info messages |
| `--no-color` | Disable colored output |
| `--verbose` | Verbose output |
| `--dry-run` | Preview without execution |

## System Commands

### system version / health / update

```bash
swarmcli system version          # Show CLI version
swarmcli system health           # Check all dependencies
swarmcli system update [branch]  # Update SwarmCLI from git (default: main)
```

### system config — manage `.swarmcli.yaml`

`.swarmcli.yaml` is the instance-level config (git tokens, secrets path, locks, default profile). Without it the CLI will not start.

```bash
swarmcli system config list              # Show current configuration
swarmcli system config get <key>         # Get value by dot-path
swarmcli system config set <key> <value> # Set value by dot-path
swarmcli system config edit              # Open in $EDITOR
swarmcli system config path              # Show config file path
swarmcli system config init              # Create config with defaults
swarmcli system config reset             # Reset to defaults (backup created)
```

**Common keys:**

| Key | Description | Example |
|-----|-------------|---------|
| `state.default_profile` | Default profile | `server-dev` |
| `paths.secrets` | Secrets directory | `.secrets` |
| `paths.locks` | Locks directory | `.locks` |
| `git.auth.http_token` | Git HTTPS token | `glpat-xxx` |
| `git.auth.http_user` | Git username (optional) | `deploy-token` |
| `operations.timeout` | General timeout (sec) | `900` |
| `operations.lock_timeout` | Lock timeout (sec) | `3600` |
| `operations.log_format` | Log format | `text` or `json` |

**Examples:**

```bash
# Set git token
swarmcli system config set git.auth.http_token "glpat-xxxxxxxxxxxx"

# Check current profile
swarmcli system config get state.default_profile

# Set secrets path
swarmcli system config set paths.secrets "/opt/secrets"

# View full config
swarmcli system config list

# Reset if config is corrupted
swarmcli system config reset
```

> `install.sh` creates this file interactively. To create it manually: `swarmcli system config init`.

## Profile Commands

```bash
swarmcli use <name>              # Set default profile
swarmcli use --show              # Show current profile
swarmcli use --clear             # Clear default profile
swarmcli profile ls              # List profiles
swarmcli profile inspect [name]  # Profile details
```

## Stack Commands

```bash
swarmcli ls                      # List stacks
swarmcli ps [stack]              # Service status
swarmcli inspect <stack>         # Stack details
swarmcli check [stack]           # Validate configuration
swarmcli logs <stack> [--service <name>] [--tail N]  # Service logs
```

## Build & Deploy

### deploy

```bash
swarmcli deploy [stack] [flags]
```

| Flag | Description |
|------|-------------|
| `--service <name>` | Deploy specific service |
| `--branch <name>` | Branch for previous `--service` |
| `--commit <sha>` | Commit for previous `--service` (requires `--branch`) |
| `--with-secrets` | Sync secrets before deploy |
| `--no-build` | Skip image build |
| `--config-only` | Config only, no rebuild |
| `--force` | Force rebuild |
| `--no-cache` | No Docker cache |
| `--parallel` | Parallel image build (up to 4) |
| `--prune` | Remove old images after deploy |
| `--dry-run` | Preview without execution |

**Per-service branch targeting:**

```bash
swarmcli deploy my-app \
  --service api --branch feature/auth --commit abc123 \
  --service web --branch develop \
  --service worker
```

### build

```bash
swarmcli build [stack] [--service <name>] [--branch <name>] [--force] [--no-cache]
```

### sync

```bash
swarmcli sync [stack] [--tree] [--verbose]
```

Aliases: `pull`, `repo sync`

### down

```bash
swarmcli down [stack] [--force]
```

Aliases: `rm`, `remove`

### rollback

```bash
swarmcli rollback <stack> [--to-version N] [--dry-run]
```

### diff

```bash
swarmcli diff [--since <ref>]
```

### apply

```bash
swarmcli apply
```

## Secret Commands

```bash
swarmcli secret ls                          # List secrets
swarmcli secret check <stack>               # Check stack secrets
swarmcli secret sync                        # Sync all secrets
swarmcli secret create <name> [options]     # Create secret
swarmcli secret generate <name> [options]   # Generate random secret
swarmcli secret rm <name> [options]         # Remove secret
```

### secret create options

| Option | Description |
|--------|-------------|
| `--value <val>` | Value directly |
| `--from-file <path>` | From file |
| `--stdin` | From stdin |
| `--no-docker` | File only, no Docker |
| `--force` | Overwrite existing |

### secret generate options

| Option | Description |
|--------|-------------|
| `--length <N>` | Length (default: 32) |
| `--chars <set>` | Character set (default: `A-Za-z0-9`) |

### secret rm options

| Option | Description |
|--------|-------------|
| `--keep-file` | Keep file in secrets directory |
| `--force` | Without confirmation |

## Lock Commands

```bash
swarmcli lock ls           # List active locks
swarmcli lock prune        # Remove stale locks
swarmcli lock rm <stack>   # Force release lock
```

## Registry Commands

```bash
swarmcli registry ls       # List services in registry
swarmcli registry check    # Validate SERVICE_* references
```

## Template Commands

```bash
swarmcli template init <stack>              # Initialize templating
swarmcli template render <stack> [--verbose] # Render templates
swarmcli template vars <stack>              # Show all variables
```

## Other Commands

```bash
swarmcli create            # Interactive creation wizard
swarmcli help              # Show help
swarmcli plugin            # List/run plugins
```

## Command Aliases

| Alias | Command |
|-------|---------|
| `d` | `deploy` |
| `b` | `build` |
| `s` | `ps` |
| `l` | `logs` |
| `list` | `ls` |
| `status` | `ps` |
| `rm` | `down` |
| `remove` | `down` |
| `validate` | `check` |
| `profiles` | `profile` |
| `secrets` | `secret` |
| `locks` | `lock` |

## Exit Codes

| Code | Description |
|------|-------------|
| 0 | Success |
| 1 | General / validation error |
| 2 | Build or deploy error |
| 3 | Missing secrets |
| 4 | Timeout |
| 130 | Cancelled (SIGINT) |

## Examples

```bash
# Basic workflow
swarmcli use server-dev
swarmcli ls
swarmcli deploy my-app
swarmcli ps my-app

# Feature branch deploy
swarmcli deploy my-app --service api --branch feature/new

# Rollback
swarmcli rollback my-app

# Dry-run
swarmcli deploy my-app --dry-run

# JSON output
swarmcli ps my-app --json

# Remove stack
swarmcli down my-app --force

# Secrets workflow
swarmcli secret generate db_password --length 64
swarmcli secret sync
swarmcli deploy my-app --with-secrets
```

---

See also: [[Deploy-Flow]], [[Configuration-Files]], [[Environment-Variables]]
