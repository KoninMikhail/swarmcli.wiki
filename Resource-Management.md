# Resource Management

Centralized CPU and Memory management for services.

## Concept

SwarmCLI uses a centralized `resources.yaml` file at the profile level — one file for all stack resources:

```
profiles/server-dev/stacks/
├── resources.yaml       # All limits here
├── my-app/
│   └── docker-stack.yml # No resources section needed
├── backend/
│   └── docker-stack.yml # No resources section needed
```

**Benefits:**
- Single file for all profile resources
- Easy to compare dev vs prod
- No need to edit each `docker-stack.yml`

## resources.yaml Format

```yaml
stacks:
  <stack-name>:
    <service-name>:
      limits:
        cpus: "2.0"
        memory: "2G"
      reservations:
        cpus: "0.5"
        memory: "512M"
```

## Example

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

  backend:
    main:
      limits:
        cpus: "4.0"
        memory: "4G"
      reservations:
        cpus: "1.0"
        memory: "1G"
```

## How It Works

On `swarmcli deploy`, resources from `resources.yaml` are injected into `docker-stack.yml` automatically before `docker stack deploy` runs. No manual editing of compose files needed.

**Before injection (your docker-stack.yml):**

```yaml
services:
  api:
    image: local/api:${TAG_API}
```

**After injection (what Docker receives):**

```yaml
services:
  api:
    image: local/api:${TAG_API}
    deploy:
      resources:
        limits:
          cpus: "2.0"
          memory: "2G"
        reservations:
          cpus: "0.5"
          memory: "512M"
```

## Different Resources for Dev/Prod

```yaml
# profiles/server-dev/stacks/resources.yaml
stacks:
  my-app:
    api:
      limits:
        cpus: "1.0"
        memory: "1G"

# profiles/server-prod/stacks/resources.yaml
stacks:
  my-app:
    api:
      limits:
        cpus: "4.0"
        memory: "8G"
```

## Checking Resources

```bash
docker service inspect my-app_api --format '{{.Spec.TaskTemplate.Resources}}'
docker stats
```

## Typical Project Example

```yaml
stacks:
  backend:
    api:
      limits: { cpus: "2.0", memory: "2G" }
      reservations: { cpus: "0.5", memory: "512M" }
    worker:
      limits: { cpus: "1.0", memory: "1G" }
    scheduler:
      limits: { cpus: "0.5", memory: "512M" }

  frontend:
    nginx:
      limits: { cpus: "0.5", memory: "256M" }
    app:
      limits: { cpus: "1.0", memory: "1G" }

  infrastructure:
    redis:
      limits: { cpus: "1.0", memory: "1G" }
    postgres:
      limits: { cpus: "2.0", memory: "4G" }
      reservations: { cpus: "1.0", memory: "2G" }
```

## Best Practices

1. **Always specify limits** — without limits, a container can use all server resources
2. **Use reservations for critical services** — guarantees minimum resources
3. **Leave headroom** — on a 16GB server, allocate ~12GB, leave 4GB for system
4. **CPU as strings** — `cpus: "2.0"` (not `cpus: 2.0`)
5. **Memory with units** — `"512M"`, `"2G"`, `"2048M"`

## Troubleshooting

| Error | Solution |
|-------|---------|
| "OOMKilled" | Increase memory limit in `resources.yaml` |
| "service not converging" | Check available resources: `docker info \| grep -E "CPUs\|Memory"` |
| Resources not applied | Verify stack/service names match between `resources.yaml` and `docker-stack.yml` |

---

See also: [[Profiles]], [[Configuration-Files]], [[Deployment-Guide]]
