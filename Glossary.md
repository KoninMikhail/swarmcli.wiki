# Glossary

Terms and definitions used in SwarmCLI.

## Docker Terms

| Term | Description |
|------|-------------|
| **Image** | Immutable template for creating containers. Contains code, dependencies, configuration |
| **Container** | Running instance of an image. Isolated process with its own filesystem |
| **Dockerfile** | Text file with instructions for building an image |
| **Registry** | Docker image storage (Docker Hub, GitLab Registry, etc.) |
| **Tag** | Image version. E.g.: `nginx:1.25` or `api:server-dev-abc1234` |
| **Volume** | Persistent storage for container data |
| **Network** | Virtual network for container communication |

## Docker Swarm Terms

| Term | Description |
|------|-------------|
| **Swarm** | Docker mode for container orchestration across multiple nodes |
| **Node** | Server in Swarm cluster — manager or worker |
| **Manager** | Node managing the cluster. Accepts commands, distributes tasks |
| **Worker** | Node running containers |
| **Service** | Task definition including image, ports, replicas |
| **Task** | Unit of work — one running container of a service |
| **Replica** | Number of simultaneously running service instances |
| **Stack** | Group of related services deployed together |
| **Secret** | Encrypted data (passwords, keys) available to containers |
| **Config** | Configuration files mounted into containers |

## SwarmCLI Terms

| Term | Description |
|------|-------------|
| **Profile** | Isolated configuration for a server. Contains stacks and settings |
| **Stack** | Application or microservice with its own deployment configuration |
| **Internal Service** | Service built from Git repository (`type: git`) |
| **External Service** | Service from Docker Registry (`type: registry`) |
| **Derived Service** | Service reusing another service's image (`type: none`) |
| **Hook** | Bash script executed before or after deployment |
| **Endpoint** | Service address (host:port) for inter-service communication |
| **Checkpoint** | Saved state before deploy, used for rollback |

## Configuration Files

| File | Level | Description |
|------|-------|-------------|
| `config.yaml` | Profile | Profile settings (timeouts, retry, git) |
| `globals.yaml` | Profile | Global variables for all stacks |
| `resources.yaml` | Profile | CPU/Memory limits for services |
| `endpoints.yaml` | Profile | Service address registry |
| `docker-stack.yml` | Stack | Docker Compose file for Swarm |
| `services.yaml` | Stack | Service descriptions |
| `variables.yaml` | Stack | Build and runtime variables |
| `externals.yaml` | Stack | Required secrets and configs |
| `settings.yaml` | Stack | Stack-specific settings |

## Deploy Statuses

| Status | Description |
|--------|-------------|
| `success` | Deploy successful, all services ready |
| `failed` | Deploy failed (build/start error) |
| `timeout` | Services did not become ready in time |

## Service Statuses

| Status | Description |
|--------|-------------|
| `running` | All replicas running |
| `partial` | Some replicas running |
| `stopped` | No running replicas |
| `not deployed` | Service not deployed |

---

See also: [[Profiles]], [[Stacks]], [[Services]]
