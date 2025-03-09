# 📁 Samba Shares
This guide explains how to set up and manage Samba file shares in your homelab environment.

## 📋 Overview
Samba allows you to share files and directories across your network to Windows, macOS, and Linux clients. This guide covers:
1. Installing Samba and management tools
2. Configuring shares through the Cockpit web interface
3. Setting up permissions
4. Mounting shares on client machines

## 🚀 Installation
### Server Installation
First, install Cockpit and its plugins to manage Samba more easily:
```bash
sudo dnf up -y
sudo dnf install curl -y
curl -sSL https://repo.45drives.com/setup | sudo bash
sudo dnf install cockpit cockpit-file-sharing cockpit-navigator cockpit-identities -y
sudo systemctl enable --now cockpit.socket
sudo systemctl status cockpit.socket
```

Next, install and start the Samba server:
```bash
sudo dnf install samba samba-common -y
sudo systemctl enable --now smb
sudo systemctl status smb
```

## ⚙️ Configuration
### Accessing Cockpit
Once installed:
1. Open a web browser
2. Navigate to `https://<ip-address>:9090`
3. Log in with your LXC credentials
4. If prompted to fix any issues, follow the instructions

### Setting Up Users and Groups
To manage access permissions:
1. In Cockpit, go to the "Identities" section
2. Create a new group named `smb-share`
3. Add your user to both the `users` and `smb-share` groups
4. Set up a Samba password for each user:
   ```bash
   sudo smbpasswd -a username
   ```

### Creating Shares
To create a new share:
1. In Cockpit, go to "File Sharing"
2. Click "Add Share"
3. Select the directory to share
4. Configure sharing options:
   - Name: The share name that will be visible to clients
   - Comment: Optional description
   - Access: Choose between read-only or read-write

### Configuring Permissions
For each share:
1. Click "Edit Permissions" for the share
2. Set permissions to `775`
3. Set owner to your user (e.g., `titem`)
4. Set group to `smb-share`
5. Toggle "Inherit Permissions" on
6. Enable "Windows ACLs with Linux/MacOS Support"

### Exporting Configuration
After creating your shares:
1. Export the `smb.conf` file from Cockpit
2. Copy the content to `/etc/samba/smb.conf`
3. Restart Samba to apply changes:
   ```bash
   sudo systemctl restart smb
   ```

## 🔒 Advanced Configuration
### Sample smb.conf Structure
Here's an example of what your configuration might look like:
```ini
[global]
    workgroup = WORKGROUP
    security = user
    server string = Samba Server
    log file = /var/log/samba/%m.log
    max log size = 50
    passdb backend = tdbsam
    unix password sync = yes
    vfs objects = acl_xattr
    map acl inherit = yes
    store dos attributes = yes

[Documents]
    path = /data/documents
    browseable = yes
    writable = yes
    create mask = 0775
    directory mask = 0775
    valid users = @smb-share

[Media]
    path = /data/media
    browseable = yes
    writable = yes
    create mask = 0775
    directory mask = 0775
    valid users = @smb-share
```

## 📱 Client Configuration
### Mounting Shares on Linux
To permanently mount Samba shares on Linux:
1. Create a credentials file:
   ```bash
   sudo nvim /root/.smbcredentials
   ```

2. Add your credentials:
   ```
   username=<user-name>
   password=<password>
   ```

3. Set secure permissions:
   ```bash
   sudo chmod 600 /root/.smbcredentials
   ```

4. Edit fstab to mount at boot:
   ```bash
   sudo nvim /etc/fstab
   ```

5. Add a line for each share:
   ```
   //<ip-address>/<share-path> <mount-point-path> cifs credentials=/root/.smbcredentials,uid=1000,gid=1000,dir_mode=0775,file_mode=0775 0 0
   ```

6. Create the mount points:
   ```bash
   sudo mkdir -p <mount-point-path>
   ```

7. Mount all shares:
   ```bash
   sudo mount -a
   ```

### Mounting Shares to LXC Containers
For easier mounting of SMB shares to LXC containers, use the provided helper script:

```bash
# Run on the PVE host
./scripts/lxc_samba/lxc_cifs_share.sh
```

This automated script will:
1. Configure the LXC with proper groups and permissions
2. Create mount points on the Proxmox host
3. Set up fstab entries with appropriate options
4. Add bind mounts to the LXC configuration

For more details on this process, see the [LXC Setup - Using SMB Shares with LXCs](./LXC-Setup#using-smb-shares-with-lxcs) section.

## 🛠️ Troubleshooting
### Common Issues
1. **Permission Denied Errors**
   - Verify the user has a Samba password: `sudo pdbedit -L`
   - Check file permissions on the shared directory
   - Ensure the user is in the correct group

2. **Can't See Shares**
   - Verify Samba is running: `sudo systemctl status smb`
   - Check firewall settings: `sudo firewall-cmd --list-services`
   - Add Samba to allowed services: `sudo firewall-cmd --permanent --add-service=samba`

3. **Slow Performance**
   - Try different protocol versions in your mount options:
     ```
     vers=3.0,iocharset=utf8,noperm
     ```
   - Adjust socket options in smb.conf:
     ```
     socket options = TCP_NODELAY IPTOS_LOWDELAY
     ```

4. **Connection Timeouts**
   - Check network connectivity
   - Verify hostname resolution is working
   - Try connecting by IP address instead of hostname

5. **LXC Mount Issues**
   - Check if the share is properly mounted on the Proxmox host first
   - Verify bind mount configuration in the LXC config
   - Inspect permissions on both the host mount and LXC mount point
