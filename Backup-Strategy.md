# 💾 Backup Strategy
This guide explains the comprehensive backup strategy for Proxmox LXC containers and ZFS pools in your homelab environment.

## ✨ Overview
The backup strategy implemented in this homelab provides multiple layers of protection:
1. **LXC Container Backups**: Configuration and installed software, excluding mount points
2. **ZFS Pool Backups**: Efficient snapshot-based backups of ZFS datasets
3. **Flexible Schedules**: Configurable hourly, daily, weekly, monthly, and yearly backups
4. **Per-Schedule Retention Policies**: Independent retention settings for each backup schedule
5. **Log Management**: Rotation and export of backup logs for troubleshooting

## 🚀 Setup Instructions
### LXC Container Backups
Configure Proxmox's built-in backup functionality:
1. Navigate to **Datacenter > Backup** in the Proxmox web UI
2. Create a new backup job with these settings:
   - **Storage**: Your backup SMB share
   - **Schedule**: Daily at your preferred time (e.g., `0 2 * * *`)
   - **Retention**: Keep 5 daily, 5 weekly, and 5 monthly backups
   - **Selection**: Choose your LXC containers
   - **Mode**: Snapshot
   - **Options**: Check "Exclude mount points"

For any ZFS volumes mounted to LXCs, update their backup flag:
1. In Proxmox UI: Select LXC > Resources > Select the mount point > Edit
2. Change the "Backup" option to "No"

### ZFS Pool Backups
Deploy the custom ZFS backup script on your proxmox host:
1. Save the script `/usr/local/bin/zfs_backups/`
   ```bash
   sudo mkdir -p /usr/local/bin/zfs_backups/
   sudo nvim /usr/local/bin/zfs_backups/zfs_backup.sh
   ```

2. Create a configuration file in the same directory:
   ```bash
   sudo nvim /usr/local/bin/zfs_backups/zfs_backup.yml
   # See the sample configuration below
   ```

3. Create SMB credentials file (if needed):
   ```bash
   sudo touch /root/.smbcreds
   sudo chmod 600 /root/.smbcreds
   sudo nvim /root/.smbcreds
   # Add your credentials:
   # username=your_username
   # password=your_password
   ```

4. Schedule the script (See [crontab guru](https://crontab.guru/)):
   ```bash
   sudo crontab -e
   # For daily backups at 7AM:
   0 7 * * * /usr/local/bin/zfs_backup.sh
   ```

### Sample Configuration File
```yaml
# Backup destination
backup_mount: "/mnt/pve/backups"
# SMB credentials file (if needed)
creds_file: "/root/.smbcreds"
# Default retention for backups (if not specified in schedule)
retention: 5
# Log file location
log_file: "/var/log/zfs-backup.log"
# Whether to export logs to backup location
export_logs: true
# Number of log files to keep
log_retention: 20
# Backup schedule configuration
backup_schedule:
  hourly:
    enabled: false
    retention: 24    # Keep 24 hourly backups
  daily:
    enabled: true
    retention: 7     # Keep 7 daily backups
  weekly:
    enabled: true
    day: 7           # Day of week (1-7, where 1 is Monday, 7 is Sunday)
    retention: 4     # Keep 4 weekly backups
  monthly:
    enabled: true
    day: 1           # Day of month (1-31)
    retention: 12    # Keep 12 monthly backups
  yearly:
    enabled: true
    month: 1         # Month (1-12)
    day: 1           # Day of month (1-31)
    retention: 5     # Keep 5 yearly backups
# Full ZFS pools to backup (recursive)
full_pools:
  - "media"
  - "config"
# Individual datasets to backup (non-recursive)
datasets:
  - "vault/subvol-0-disk-0/immich"
  - "vault/subvol-100-disk-0/documents"
  - "vault/subvol-101-disk-0/media"
```

## ⚙️ How It Works
### 📦 LXC Backups
Proxmox's built-in backup functionality provides:
- **Format**: VZDump format backups of LXC containers
- **Exclusions**: Mount points with backup=0 flag are excluded
- **Storage**: Backups stored on the configured SMB share
- **Retention**: Proxmox manages retention automatically (daily/weekly/monthly)
- **Consistency**: Snapshots ensure consistent backups

### 🗄️ ZFS Backups
The custom ZFS backup script (`zfs_backup.sh`) handles:
1. **Configuration Loading**: Reads settings from YAML config file
2. **Backup Classification**: Determines the backup type based on the current date/time and configuration
3. **Snapshot Creation**: Creates ZFS snapshots of configured pools/datasets
4. **Backup Transport**: Sends snapshots to backup location using `zfs send/receive`
5. **Compression**: Compresses the backups using gzip for efficient storage
6. **Cleanup**: Removes old backups and snapshots according to retention policy
7. **Logging**: Maintains detailed logs for troubleshooting

### 📆 Flexible Scheduling
The script supports multiple backup schedules:
- **Hourly**: Captures changes throughout the day (high frequency, low retention)
- **Daily**: Standard day-to-day backups
- **Weekly**: Week-by-week snapshot of your system
- **Monthly**: Monthly point-in-time recovery options
- **Yearly**: Long-term archive snapshots

Each schedule type can have its own:
- Enable/disable flag
- Custom day/month setting (when to run)
- Independent retention policy

## 🛠️ Script Customization
### Command Line Options
- Specify a custom configuration file path: `./zfs_backup.sh /path/to/config.yml`

### Dependencies
- The script requires `yq` to parse YAML files:
  ```bash
  # On Debian/Ubuntu
  apt-get install yq
  
  # Or download from GitHub
  wget https://github.com/mikefarah/yq/releases/download/v4.x.x/yq_linux_amd64 -O /usr/local/bin/yq
  chmod +x /usr/local/bin/yq
  ```

## 🔄 Restoring Backups
### 🔙 Restore LXC Backups
Use the Proxmox UI to restore containers:
1. Go to **Storage View**
2. Select the backup file (VZDump)
3. Click **Restore**
4. Select destination and options
5. Start restore process

### 🔙 Restore ZFS Backups
Use ZFS receive command to restore ZFS datasets:
```bash
# Preview restore (doesn't actually restore)
zcat /path/to/backup.zfs.gz | zfs receive -n poolname

# Actual restore
zcat /path/to/backup.zfs.gz | zfs receive poolname
```

For more targeted restores:
```bash
# Restore to a different location
zcat /path/to/backup.zfs.gz | zfs receive poolname/new-location

# Force restore (overwrite)
zcat /path/to/backup.zfs.gz | zfs receive -F poolname
```

## 📝 Logging
Logs are kept in two locations (if log export is enabled):
- **Main log file**: Defined in config (default: `/var/log/zfs-backup.log`)
- **Exported logs**: In your backup location (e.g., `/mnt/pve/backups/zfs_backups/logs/`)

Review logs regularly to ensure backups are running correctly.

## 🔍 Testing Backups
To ensure your backup strategy works:
1. **Regular Test Restores**: Perform test restores quarterly
2. **Verification**: Verify backup integrity using:
   ```bash
   # For ZFS backups
   zcat /path/to/backup.zfs.gz | zfs receive -n poolname
   
   # For LXC backups
   vzdump --restore-check /path/to/backup.tar.gz
   ```

3. **Documentation**: Keep notes of test results and any issues encountered

## 🛠️ Troubleshooting
### Common Issues
1. **Failed ZFS Snapshots**
   - Check ZFS pool health: `zpool status`
   - Verify sufficient space: `zfs list`
   - Review logs: `cat /var/log/zfs-backup.log`

2. **Mounting Issues**
   - Check SMB credentials
   - Verify network connectivity
   - Manually test mount: `mount -t cifs //server/share /mnt/test`

3. **Configuration File Issues**
   - Verify YAML syntax is correct
   - Check permissions on config file
   - Run with verbose output: `bash -x /usr/local/bin/zfs_backup.sh`

4. **YQ Issues**
   - Verify yq is installed: `yq --version`
   - Check yq is accessible in PATH
   - Try with absolute path to yq if needed
