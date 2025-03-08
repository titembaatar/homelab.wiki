# 💾 Backup Strategy
This guide explains the comprehensive backup strategy for Proxmox LXC containers and ZFS pools in your homelab environment.

## ✨ Overview
The backup strategy implemented in this homelab provides multiple layers of protection:
1. **LXC Container Backups**: Configuration and installed software, excluding mount points
2. **ZFS Pool Backups**: Efficient snapshot-based backups of ZFS datasets
3. **Retention Policy**: Keeping daily, weekly, and monthly backups with 5 backups for each type
4. **Log Management**: Rotation and export of backup logs for troubleshooting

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
Deploy the custom ZFS backup script:
1. Save the script to your preferred location:
   ```bash
   sudo mkdir -p /usr/local/bin
   sudo cp ./scripts/backups/zfs_backup.sh /usr/local/bin/
   sudo chmod +x /usr/local/bin/zfs_backup.sh
   ```

2. Create SMB credentials file (if needed for manual mounting):
   ```bash
   sudo nvim /root/.smbcreds
   # Add your credentials:
   # username=your_username
   # password=your_password
   sudo chmod 600 /root/.smbcreds
   ```

3. Configure the script by editing variables:
   ```bash
   sudo nvim /usr/local/bin/zfs_backup.sh
   # Adjust these variables:
   # - FULL_POOL="config"  # ZFS pool to backup entirely
   # - PHOTO_DATASET="vault/subvol-0-disk-0/immich" # Specific dataset/path to backup
   # - BACKUP_MOUNT="/mnt/pve/backups" # Where your SMB share is mounted
   ```

4. Schedule the script:
   ```bash
   sudo crontab -e
   # Add this line (runs daily at 7 AM):
   0 7 * * * /usr/local/bin/zfs_backup.sh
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
1. **Backup Classification**: Determines the backup type (daily/weekly/monthly) based on the current date
2. **Snapshot Creation**: Creates ZFS snapshots of configured pools/datasets
3. **Backup Transport**: Sends snapshots to backup location using `zfs send/receive`
4. **Compression**: Compresses the backups using gzip for efficient storage
5. **Cleanup**: Removes old backups and snapshots according to retention policy
6. **Logging**: Maintains detailed logs for troubleshooting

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
Logs are kept in two locations:
- **/var/log/zfs-backup.log**: Main log file on the Proxmox host
- **/mnt/pve/backups/zfs_backups/logs/**: Exported logs on the backup storage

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

3. **Retention Policy Not Working**
   - Check script execution in crontab
   - Verify permissions on backup directories
   - Check available space on backup target
