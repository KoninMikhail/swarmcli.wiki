# Troubleshooting

Solutions for common problems when working with SwarmCLI.

## Diagnostic Commands

```bash
swarmcli system health              # Check system dependencies
swarmcli check my-stack             # Validate stack configuration
swarmcli ps my-stack                # Service status
swarmcli logs my-stack --service api # Service logs
```

```bash
docker service ls                              # All services
docker service ps my-stack_api --no-trunc      # Service tasks
docker service logs my-stack_api --tail 100    # Docker logs
docker service inspect my-stack_api            # Full inspect
```

---

## Installation Issues

### "command not found: swarmcli"

Symlink not created or not in PATH.

```bash
sudo ln -sf /opt/swarmcli/bin/swarm.sh /usr/local/bin/swarmcli

# Or use alias
echo 'alias swarmcli="$HOME/swarmcli/bin/swarm.sh"' >> ~/.bashrc
source ~/.bashrc
```

### "Permission denied"

```bash
chmod +x /opt/swarmcli/bin/swarm.sh
chmod +x /opt/swarmcli/bin/lib/*.sh

# Docker access
sudo usermod -aG docker $USER
exit  # Re-login!
```

### "bash: bad array subscript"

Bash version < 4.0:

```bash
bash --version
sudo apt update && sudo apt install bash
```

---

## Profile Issues

### "profile not found"

```bash
swarmcli profile ls        # Check existing profiles
ls -la profiles/           # Verify directory structure
```

### "no default profile set"

```bash
swarmcli use server-dev
swarmcli use --show        # Verify
```

---

## Validation Issues

### "services.yaml not found"

Stack is missing `services.yaml`. Check structure:

```bash
ls -la profiles/server-dev/stacks/my-stack/
```

### "unknown service type"

Valid types are: `git`, `registry`, `none`.

### "required secret not found"

```bash
docker secret ls                     # Check Docker secrets
swarmcli secret sync                 # Sync from files
swarmcli secret create my_secret     # Create missing secret
```

---

## Git Issues

### "repository not synced"

```bash
swarmcli sync my-stack
```

### "Permission denied (publickey)"

```bash
ssh -T git@github.com
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### "could not resolve host"

```bash
nslookup github.com
ping github.com
export GIT_HTTP_TOKEN="your-token"   # Try HTTPS instead
```

---

## Build Issues

### "build failed after retries"

```bash
swarmcli build my-stack --verbose    # Verbose output
cd /opt/swarmcli/repos/api && docker build -t test:latest .  # Manual build
```

### "no space left on device"

```bash
docker system prune -a --volumes
swarmcli deploy my-stack --prune     # Clean old images
df -h
```

### "BuildKit not supported"

```bash
docker --version                     # Check version (need 20.10+)
export DOCKER_BUILDKIT=0             # Workaround: disable BuildKit
```

---

## Deploy Issues

### "cannot acquire deployment lock"

Another deploy in progress or stuck lock:

```bash
swarmcli lock ls          # Check locks
swarmcli lock prune       # Clean stale locks
swarmcli lock rm my-stack # Force remove
```

### "timeout waiting for services"

Services didn't start in time:

```bash
# Increase timeout in stack settings.yaml:
# services_ready_timeout: 120

# Check the cause
docker service ps my-stack_api --no-trunc
docker service logs my-stack_api --tail 50
```

### "image not found"

```bash
docker images | grep my-stack
swarmcli build my-stack --force
swarmcli deploy my-stack --force
```

### "network not found"

```bash
docker network create --driver overlay my-network
```

Or define in `docker-stack.yml`:

```yaml
networks:
  my-network:
    driver: overlay
```

---

## Resource Issues

### "OOMKilled"

Service exceeded memory limit. Increase in `resources.yaml`:

```yaml
stacks:
  my-stack:
    api:
      limits:
        memory: "4G"    # Was 2G
```

### "no resources available"

```bash
docker node ls
docker node inspect <node-id> --format '{{.Description.Resources}}'
```

Reduce reservations if needed.

---

## Hook Issues

### "hook not executable"

```bash
chmod +x hooks/pre-deploy.sh
chmod +x hooks/post-deploy.sh
```

### "hook failed with exit code"

```bash
cd profiles/server-dev/stacks/my-stack
STACK=my-stack SWARM_PROFILE=server-dev ./hooks/pre-deploy.sh
```

---

## Secret Issues

### "secret already exists"

```bash
swarmcli secret rm old_secret --force
swarmcli secret create old_secret
```

### "secret not accessible"

Ensure the secret is mounted to the service in `docker-stack.yml`:

```yaml
services:
  api:
    secrets:
      - pg_password
secrets:
  pg_password:
    external: true
```

---

## Debugging Tips

```bash
# Verbose mode
swarmcli deploy my-stack --verbose

# JSON logs
swarmcli deploy my-stack --json 2>&1 | jq .

# Dry-run (preview)
swarmcli deploy my-stack --dry-run

# Docker service debugging
docker service logs my-stack_api -f --timestamps
docker inspect $(docker service ps -q my-stack_api | head -1)
docker exec -it $(docker ps -q -f name=my-stack_api) /bin/sh
```

## Useful Docker Commands

```bash
docker service update --force my-stack_api   # Restart service
docker service scale my-stack_api=3          # Scale
docker system prune -a --volumes             # Cleanup
```

---

See also: [[Deploy-Flow]], [[CLI-Reference]], [[Secrets-Management]]
