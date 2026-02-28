# Installation

## Install via Script (Recommended)

The interactive installer checks dependencies, configures `.swarmcli.yaml`, sets up CLI access, and optionally sets the default profile.

```bash
git clone https://github.com/KoninMikhail/swarmcli.git ~/swarmcli
cd ~/swarmcli
./install.sh
```

The installer will:
- Check dependencies (Git, jq, Docker, Python, Jinja2, PyYAML) — can install Python packages if missing
- Create `.swarmcli.yaml` (Git token, secrets path)
- Set up CLI: symlink in `~/.local/bin` or alias in shell rc
- Show profiles and ask to set default (if profiles exist)

**If no profiles exist** — create one after install:

```bash
swarmcli create
# Select: Profile (server configuration)
# Follow prompts, then:
swarmcli use <profile-name>
```

See [[Create-Profile]] for the full guide.

**Options:**

| Flag | Description |
|------|-------------|
| `--yes` | Non-interactive mode |
| `--dry-run` | Preview without changes |
| `--skip-deps` | Skip dependency check |
| `--no-symlink` | Don't create symlink |
| `--force` | Overwrite existing config |

## Manual Install

### Step 1: Clone

```bash
# Home directory
git clone https://github.com/KoninMikhail/swarmcli.git ~/swarmcli
cd ~/swarmcli

# Or /opt (FHS compliant)
sudo mkdir -p /opt/swarmcli && sudo chown $USER:$USER /opt/swarmcli
git clone https://github.com/KoninMikhail/swarmcli.git /opt/swarmcli
cd /opt/swarmcli
```

### Step 2: Verify

```bash
./bin/swarm.sh system health
```

### Step 3: Profile and CLI

```bash
# Create profile
./bin/swarm.sh create
# Select: Profile (server configuration)

# Set default profile
./bin/swarm.sh use <profile-name>

# Add alias
echo 'alias swarmcli="/path/to/swarmcli/bin/swarm.sh"' >> ~/.bashrc
source ~/.bashrc
```

## Post-Installation Structure

```
<INSTALL_ROOT>/
├── bin/
│   ├── swarm.sh              # CLI entry point
│   └── lib/                  # Modules
├── profiles/
│   └── my-server/            # Your profile
│       ├── config.yaml       # Configuration
│       └── stacks/           # Application stacks
│           ├── globals.yaml  # Global variables
│           └── resources.yaml # CPU/Memory limits
├── .secrets/                 # Secrets (not in git!)
├── repos/                    # Git repositories (auto-created)
└── .swarmcli.yaml           # Config and saved profile
```

## Multi-Server Setup

Create separate profiles for each server:

```
profiles/
├── server-dev/      # Development
├── server-staging/  # Staging
├── server-prod/     # Production
└── server-db/       # Database server
```

On each server:

```bash
git clone ... /opt/swarmcli
swarmcli use server-prod   # or server-dev
```

## Updating

```bash
# Manual
cd ~/swarmcli && git pull origin main

# Via CLI
swarmcli system update
```

## Configuring Secrets

```bash
# Via CLI (recommended)
swarmcli secret create db_password

# Manual
mkdir -p .secrets && chmod 700 .secrets
echo "my_password" > .secrets/db_password
chmod 600 .secrets/db_password
```

See [[Secrets-Management]] for the full guide.

## Verifying Installation

```bash
swarmcli system version     # Version
swarmcli profile ls         # List profiles
swarmcli ls                 # List stacks
```

## Troubleshooting

### "command not found: swarmcli"

```bash
# Use full path
~/swarmcli/bin/swarm.sh system version

# Or add alias
echo 'alias swarmcli="$HOME/swarmcli/bin/swarm.sh"' >> ~/.bashrc
source ~/.bashrc
```

### "profile not found"

```bash
swarmcli profile ls         # Check existing
swarmcli create             # Create new via wizard
```

### "permission denied"

```bash
sudo usermod -aG docker $USER
exit  # Re-login!
```

### "Docker daemon not running"

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

---

**Next:** [[Quick-Start]]
