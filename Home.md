# 🏠 Homelab Wiki
Welcome to the documentation wiki for my homelab setup. This wiki provides detailed explanations and instructions for setting up and maintaining various components of the homelab infrastructure.

## 📚 Wiki Contents

### Core Infrastructure
- [LXC Setup](./LXC-Setup) - Basic setup for LXC containers
- [Samba Shares](./Samba-Shares) - File sharing configuration
- [Docker Environment](./Docker-Environment) - Container management
- [Caddy Proxy](./Caddy-Proxy) - Reverse proxy configuration
- [Network Setup](./Network-Setup) - Tailscale VPN and Pi-hole DNS
- [Backup Strategy](./Backup-Strategy) - ZFS and LXC backup procedures

### Scripts Reference
The repository contains several automation scripts to make deployment easier:
- `add_container.sh` - Adds new Docker containers with proper configuration
- `caddy/add_app.sh` - Configures Caddy reverse proxy for applications
- `caddy/install.sh` - Sets up the Caddy reverse proxy LXC
- `network/install.sh` - Configures networking components
- `backups/zfs_backup.sh` - Handles ZFS snapshot backup procedures

## 🛠️ Getting Started
If you're setting up a new homelab environment using this repository:

1. Start with the [LXC Setup](./LXC-Setup) guide
2. Configure [Samba Shares](./Samba-Shares.md) to access your ZFS pools
3. Configure [Caddy Proxy](./Caddy-Proxy) for reverse proxy
4. Configure [Network Setup](./Network-Setup) for Tailscale and PiHole
5. Set up [Docker Environment](./Docker-Environment) for applications
6. Implement [Backup Strategy](./Backup-Strategy) for data protection
