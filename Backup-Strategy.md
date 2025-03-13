# 💾 Backup Strategy
This guide explains how to implement a comprehensive backup solution for your homelab using ZFS snapshots, focusing on scheduling, retention policies, and automation.

## 📋 Overview
This guide covers:
1. Setting up ZFS dataset backups
2. Configuring backup schedules and retention policies
3. Automating backups with cron jobs
4. Monitoring and maintenance of backups

## 🚀 ZFS Backup Script
The `zfs_backup.sh` script provides an automated solution for backing up ZFS datasets with configurable retention policies.

### How It Works
The backup process follows these steps:
1. Reads configuration from `config.yml`
2. Creates a ZFS snapshot for each datasets
3. Performs a full send of the snapshot to the backup location
4. Deletes the snapshot on the source system
5. Applies retention policies to clean up old backups
6. Maintains logs with configurable retention

## ⚙️ Configuration
### Configuration File Structure
All backup settings are managed through the `config.yml` file:
```yaml
backup_dir: /mnt/pve/backup/zfs_backup
log_dir: /mnt/pve/backup/zfs_backup/log
log_retention: 20

backup_schedule:
  hourly:
    enabled: false
    retention: 24
  daily:
    enabled: true
    retention: 7
  weekly:
    enabled: true
    retention: 4
  monthly:
    enabled: true
    retention: 12
  yearly:
    enabled: true
    retention: 2

datasets:
  - "config/config"
  - "vault/db"
```

### Key Configuration Options
- `backup_dir`: Location where backups are stored
- `log_dir`: Location for backup logs
- `log_retention`: Number log files to keep
- `backup_schedule`: Defines which schedules are enabled and their retention periods
- `datasets`: List of ZFS datasets to back up

## 📅 Scheduling with Crontab
### Recommended Crontab Configuration
Set up automated backups using crontab with staggered start times to prevent overlaps:
```
0  7 * * * /path/to/zfs_backup.sh daily
15 7 * * 7 /path/to/zfs_backup.sh weekly
30 7 1 * * /path/to/zfs_backup.sh monthly
45 7 1 1 * /path/to/zfs_backup.sh yearly
```

This configuration:
- Runs daily backups at 7:00 AM every day
- Runs weekly backups at 7:15 AM every Sunday
- Runs monthly backups at 7:30 AM on the 1st day of each month
- Runs yearly backups at 7:45 AM on January 1st

To add these entries to your crontab:
```bash
crontab -e
```

## 📂 Backup Storage Structure
The backup script organizes backups in this structure:
```
/mnt/pve/backup/zfs_backup/
├── daily/
│   ├── 240313_070000_config_config.zfs
│   ├── 240313_070000_vault_db.zfs
│   └── ...
├── weekly/
│   ├── 240310_071500_config_config.zfs
│   ├── 240310_071500_vault_db.zfs
│   └── ...
├── monthly/
│   └── ...
├── yearly/
│   └── ...
└── log/
    ├── 240313_070000_daily_backup.log
    └── ...
```

## 🔄 Restoration Process
To restore a dataset from backup:
```bash
# Restore a dataset from a full backup
zfs receive tank/newdataset < /mnt/pve/backup/zfs_backup/daily/240313_070000_config_config.zfs
```

> ⚠️ **Important**: The script prioritizes safety and simplicity by performing full backups for each dataset. While this consumes more storage space than incremental backups, it ensures that each backup is completely independent and can be restored without dependencies on other backups.

## 🛠️ Troubleshooting
### Common Issues
1. **Backup Space Issues**
   - Check available space in backup location
   - Consider increasing retention on large backups
   ```bash
   df -h /mnt/pve/backup
   ```

2. **Backup Failures**
   - Check logs for specific error messages
   ```bash
   cat /mnt/pve/backup/zfs_backup/log/latest_error.log
   ```

3. **Permission Problems**
   - Ensure the script has appropriate permissions
   - Check ownership of backup directories
   ```bash
   ls -la /mnt/pve/backup/zfs_backup
   ```

## 📋 Maintenance Tasks
### Regular Verification
Periodically verify your backups:
```bash
# List all backups
find /mnt/pve/backup/zfs_backup -name "*.zfs" | sort

# Check backup integrity (reads through the backup file)
zfs receive -n tank/test < /mnt/pve/backup/zfs_backup/daily/240313_070000_config_config.zfs
```
