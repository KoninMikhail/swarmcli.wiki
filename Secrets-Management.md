# Secrets Management

Secrets are managed via Docker Swarm Secrets and never end up in git.

## What Goes Where

**Secrets (NOT in git) → Docker Swarm Secrets:**
- Passwords, API keys, tokens, private keys

**Configuration (in git) → variables.yaml:**
- Hosts, ports, log levels, feature flags, timeouts

## File Structure

```
/opt/
├── swarmcli/                    # SwarmCLI root
│   └── profiles/<profile>/
│       └── stacks/<stack>/
│           └── externals.yaml   # List of required secrets
└── secrets/                     # SECRETS_ROOT (outside swarmcli!)
    ├── db_password
    ├── jwt_private_key
    └── api_key
```

> Secrets are stored **outside** the swarmcli directory in `SECRETS_ROOT`. This ensures isolation from the CLI repository and safe updates.

## Creating Secrets

### Via CLI (recommended)

```bash
# Interactive input (hidden)
swarmcli secret create db_password

# From value
swarmcli secret create db_password --value "my_secure_password"

# From file
swarmcli secret create jwt_key --from-file /path/to/key.pem

# From stdin (useful in CI/CD)
echo "$SECRET_VALUE" | swarmcli secret create api_key --stdin

# Generate random secret
swarmcli secret generate db_password --length 32
```

### Manual

```bash
SECRETS_DIR="/opt/secrets"
mkdir -p "$SECRETS_DIR" && chmod 700 "$SECRETS_DIR"
echo -n "my_secure_password" > "$SECRETS_DIR/db_password"
chmod 600 "$SECRETS_DIR/db_password"
```

## Declaring Required Secrets

In `externals.yaml`:

```yaml
secrets:
  - db_password
  - jwt_private_key
  - api_key
```

SwarmCLI verifies all secrets exist before deploy.

## Using Secrets in docker-stack.yml

```yaml
services:
  api:
    image: local/api:${TAG_API}
    environment:
      DATABASE_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    external: true
```

## Reading Secrets in Applications

### Node.js

```javascript
const fs = require('fs');
const dbPassword = fs.readFileSync('/run/secrets/db_password', 'utf8').trim();
```

### Python

```python
with open('/run/secrets/db_password') as f:
    db_password = f.read().strip()
```

### Go

```go
data, _ := os.ReadFile("/run/secrets/db_password")
dbPassword := strings.TrimSpace(string(data))
```

## CLI Commands

```bash
# List secrets in Docker Swarm
swarmcli secret ls

# Check stack secrets
swarmcli secret check <stack>

# Sync all secrets to Docker Swarm
swarmcli secret sync

# Create secret
swarmcli secret create <name> [--value <val>] [--from-file <path>] [--stdin]

# Generate random secret
swarmcli secret generate <name> [--length N] [--chars CHARS]

# Remove secret
swarmcli secret rm <name> [--keep-file] [--force]
```

## Secret Rotation

When `swarmcli secret sync` detects an existing secret has changed, it performs **atomic rotation** — zero-downtime update:

1. Creates versioned copy: `db_password_v1709042400`
2. Updates each service via `docker service update`
3. Removes old secret
4. Re-creates with new content
5. Cleans up versioned copies on next deploy

Inside containers, `/run/secrets/db_password` stays the same.

### Updating a Secret

```bash
# Update value and sync
swarmcli secret create db_password --value "new_password" --force
swarmcli secret sync

# Or during deploy
swarmcli deploy my-app --with-secrets
```

## Best Practices

1. **File permissions:** `chmod 600` on secret files, `chmod 700` on secrets directory
2. **Repository isolation:** secrets outside swarmcli directory
3. **Never log secrets** — use `[REDACTED]` in logs
4. **Use `_FILE` pattern** — pass file paths, not values, via environment
5. **Validate before deploy** — `swarmcli secret check <stack>`
6. **Generate passwords** — `swarmcli secret generate` for strong random passwords

## Security Checklist

- [ ] All secret files have `600` permissions
- [ ] `SECRETS_ROOT` directory has `700` permissions
- [ ] `SECRETS_ROOT` is outside swarmcli repository
- [ ] `variables.yaml` files do NOT contain secrets
- [ ] `externals.yaml` is up to date for each stack
- [ ] Applications read secrets from `/run/secrets/`
- [ ] Secrets are not logged

## Troubleshooting

| Error | Solution |
|-------|---------|
| "Required secrets missing" | Run `swarmcli secret sync` |
| "Secret already exists" | Use `--force` flag |
| "Permission denied" | Fix: `chmod 600 <file>`, `chmod 700 <dir>` |
| "Secret is in use" | `swarmcli secret sync` handles rotation automatically |
| "Secret file not found" | Create via `swarmcli secret create <name>` |

---

See also: [[Stacks]], [[Deploy-Flow]], [[CLI-Reference]]
