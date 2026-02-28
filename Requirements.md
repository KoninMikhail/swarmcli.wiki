# Requirements

> **Platform:** SwarmCLI is designed for **Linux servers** (Ubuntu 20.04+, Debian 11+, CentOS 8+, and other modern Linux distributions with Bash 4.0+).

## Minimum Requirements

| Component | Version | Verification |
|-----------|---------|--------------|
| **Linux** | Ubuntu 20.04+ / Debian 11+ / CentOS 8+ | `lsb_release -a` |
| **Docker** | 20.10+ | `docker --version` |
| **Docker Swarm** | active | `docker info \| grep Swarm` |
| **Git** | 2.0+ | `git --version` |
| **jq** | 1.6+ | `jq --version` |
| **Bash** | 4.0+ | `bash --version` |
| **Python** | 3.x | `python3 --version` |
| **Jinja2** | 2.10+ | `python3 -c "import jinja2; print(jinja2.__version__)"` |
| **PyYAML** | — | `python3 -c "import yaml; print(yaml.__version__)"` |

## Dependency Check

SwarmCLI includes automatic verification:

```bash
swarmcli system health
```

Symbols: `✓` OK | `✗` critical error | `⚠` warning | `○` optional missing

Example output:

```
Platform: Linux (linux)
Package Manager: apt

=== Critical Dependencies ===
✓ Bash 5.1.16(1)-release (required: 4.0+)
✓ Docker version 24.0.7, build afdd53b - Swarm active
✓ git version 2.43.0
✓ jq-1.6
✓ Python 3.12.3 with Jinja2 3.1.6 and PyYAML 6.0.1

=== Optional Dependencies ===
✓ Docker Buildx v0.12.0

=== Summary ===
✓ All critical dependencies are properly configured
```

## Installing Dependencies

### Docker

```bash
curl -fsSL https://get.docker.com | bash
sudo usermod -aG docker $USER
exit  # Re-login to apply
```

### Docker Swarm

```bash
docker swarm init
docker info | grep -i swarm
# Swarm: active
```

### Git

```bash
sudo apt update && sudo apt install -y git
```

### jq

```bash
# Ubuntu/Debian
sudo apt install -y jq

# CentOS/RHEL
sudo yum install -y jq
```

### Python + Libraries

```bash
# Usually pre-installed
python3 --version

# Install Jinja2 and PyYAML
pip3 install jinja2 pyyaml
```

> The installer (`install.sh`) will automatically offer to install Jinja2 and PyYAML if missing.

## Network Requirements

### Git Repository Access

```bash
# SSH
ssh -T git@github.com

# HTTPS
export GIT_HTTP_TOKEN="your-token"
```

### Docker Registry (optional)

```bash
docker login registry.example.com
```

## Firewall Ports

For Docker Swarm to work, ensure these ports are open:

| Port | Protocol | Purpose |
|------|----------|---------|
| 2377 | TCP | Cluster management |
| 7946 | TCP/UDP | Node communication |
| 4789 | UDP | Overlay network |

```bash
sudo ufw allow 2377/tcp
sudo ufw allow 7946/tcp
sudo ufw allow 7946/udp
sudo ufw allow 4789/udp
```

## Limitations

- Windows — only via WSL2
- macOS — only for local development
- Docker Compose v1 — not supported (use Compose v2 or Docker Stack)
- Kubernetes — not supported (SwarmCLI is Docker Swarm only)

## Pre-Installation Checklist

- [ ] Ubuntu 20.04+ LTS
- [ ] Docker 20.10+ installed
- [ ] Docker Swarm initialized (`docker swarm init`)
- [ ] Git 2.0+ installed
- [ ] jq 1.6+ installed
- [ ] Python 3.x with Jinja2 and PyYAML
- [ ] SSH access to Git repositories configured
- [ ] User in `docker` group

---

**Next:** [[Installation]]
