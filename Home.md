# 🏠 Homelab Wiki
Welcome to the documentation wiki for my homelab setup. This wiki provides detailed explanations and instructions for setting up and maintaining various components of the homelab infrastructure.

## 🧩 Infrastructure Components
### 🛠️ Core Setup
- [LXC Setup](./LXC-Setup) - Container creation and base configuration
- [Files Sharing](./Files-Sharing.md) - Network file sharing configuration
- [Caddy Proxy](./Caddy-Proxy) - Reverse proxy for secure service access
- [Network Setup](./Network-Setup) - Tailscale VPN and Pi-hole DNS

### 🔄 Services & Applications
- [Docker Environment](./Docker-Environment) - Container management system
- [Immich Setup](./Immich-Setup) - Self-hosted photo and video backup solution

### 🔒 Maintenance & Security
- [Backup Strategy](./Backup-Strategy) - ZFS and LXC backup procedures

## ⚙️ Automation Scripts
The repository contains several helper scripts to make deployment easier:

| Script | Purpose |
|--------|---------|
| `add_container.sh` | Streamlines Docker container deployment |
| `caddy/add_app.sh` | Add Caddy reverse proxy entries |
| `caddy/install.sh` | Install the Caddy reverse proxy LXC |
| `network/install.sh` | Install Tailscale and Pi-hole LXC |
| `lxc_samba/lxc_cifs_share.sh` | Mount SMB/CIFS shares to LXC containers |
| `backups/zfs_backup.sh` | Handles ZFS snapshot backups |

## 🚀 Deployment Workflow
For setting up a new homelab environment using this repository, follow this recommended sequence:

1. **Base Infrastructure**
   - Set up LXC containers following the [LXC Setup](./LXC-Setup) guide
   - Set up [Files Sharing](./Files-Sharing.md) for file access
   - Set up [Caddy Proxy](./Caddy-Proxy) for reverse proxy
   - Configure networking with [Network Setup](./Network-Setup)

2. **Service Deployment**
   - Configure the [Docker Environment](./Docker-Environment) for applications
   - Deploy specific applications like [Immich](./Immich-Setup)

3. **Maintenance & Security**
   - Implement the [Backup Strategy](./Backup-Strategy) for data protection
