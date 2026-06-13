# Backup and Recovery Best Practices

Comprehensive backup strategy to protect your data.

## Table of Contents

1. [Backup Strategy](#backup-strategy)
2. [Backup Methods](#backup-methods)
3. [Backup Scheduling](#backup-scheduling)
4. [Recovery Procedures](#recovery-procedures)
5. [Testing and Verification](#testing-and-verification)
6. [Backup Storage](#backup-storage)
7. [Disaster Recovery](#disaster-recovery)

## Backup Strategy

### 3-2-1 Backup Rule

The industry standard for data protection:

- **3 Copies:** Original data + 2 backups
- **2 Media Types:** Local storage + external media
- **1 Off-Site:** At least one copy stored remotely

### Backup Frequency

Determine based on data change rate:

**Critical Data:** Daily backups
**Important Data:** Weekly backups
**Non-Critical Data:** Monthly backups

### Retention Policy

Define how long to keep backups:

```
Daily backups: Keep 7 days
Weekly backups: Keep 4 weeks
Monthly backups: Keep 12 months
Yearly backups: Keep indefinitely
```

## Backup Methods

### Full Backup

Complete copy of all data:

```bash
# Full system backup
sudo tar -czf /backup/full_backup_$(date +%Y%m%d).tar.gz \
  --exclude=/proc \
  --exclude=/sys \
  --exclude=/dev \
  --exclude=/run \
  /

# Backup specific directory
tar -czf backup_$(date +%Y%m%d).tar.gz /home/user/data
```

### Incremental Backup

Only changes since last backup:

```bash
# Create full backup first
tar -czf /backup/full_backup.tar.gz /home/user/data

# Create incremental backup
tar -czf /backup/incremental_$(date +%Y%m%d).tar.gz \
  --newer-mtime-than /backup/full_backup.tar.gz \
  /home/user/data
```

### Differential Backup

Changes since last full backup:

```bash
# Create full backup
tar -czf /backup/full_backup.tar.gz /home/user/data

# Create differential backup
tar -czf /backup/differential_$(date +%Y%m%d).tar.gz \
  --newer-mtime-than /backup/full_backup.tar.gz \
  /home/user/data
```

### Rsync Backup

Efficient incremental backup:

```bash
# Install rsync
sudo apt install rsync

# Backup to local drive
rsync -av --delete /home/user/data /backup/

# Backup to remote server
rsync -av --delete -e ssh /home/user/data user@backup-server:/backups/

# Backup with compression
rsync -avz --delete /home/user/data /backup/
```

### Docker Container Backup

```bash
# Backup container volume
docker run --rm --volumes-from container_name \
  -v $(pwd):/backup \
  ubuntu tar czf /backup/container_backup.tar.gz /data

# Backup container image
docker save image_name | gzip > image_backup.tar.gz

# Backup Docker Compose configuration
tar -czf docker-compose_backup.tar.gz docker-compose.yml
```

## Backup Scheduling

### Automated Backup Script

```bash
#!/bin/bash
# backup.sh - Automated backup script

BACKUP_DIR="/mnt/backup"
SOURCE_DIR="/home"
DATE=$(date +%Y%m%d_%H%M%S)
LOG_FILE="/var/log/backup.log"

echo "Backup started at $(date)" >> $LOG_FILE

# Create backup
tar -czf "$BACKUP_DIR/backup_$DATE.tar.gz" "$SOURCE_DIR" 2>> $LOG_FILE

# Check if successful
if [ $? -eq 0 ]; then
    echo "Backup successful: backup_$DATE.tar.gz" >> $LOG_FILE
else
    echo "Backup failed!" >> $LOG_FILE
    exit 1
fi

# Keep only last 7 backups
find "$BACKUP_DIR" -name "backup_*.tar.gz" -mtime +7 -delete

# Calculate size
SIZE=$(du -sh "$BACKUP_DIR/backup_$DATE.tar.gz" | cut -f1)
echo "Backup size: $SIZE" >> $LOG_FILE
echo "Backup completed at $(date)" >> $LOG_FILE
```

### Schedule with Cron

```bash
# Edit crontab
sudo crontab -e

# Add backup job (daily at 2 AM)
0 2 * * * /usr/local/bin/backup.sh

# Add backup job (weekly on Sunday)
0 3 * * 0 /usr/local/bin/backup.sh

# Add backup job (monthly on 1st)
0 4 1 * * /usr/local/bin/backup.sh

# View scheduled jobs
sudo crontab -l
```

### Systemd Timer (Alternative)

```bash
# Create service file
sudo nano /etc/systemd/system/backup.service

[Unit]
Description=Home Server Backup
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
User=root

# Create timer file
sudo nano /etc/systemd/system/backup.timer

[Unit]
Description=Daily Backup Timer
Requires=backup.service

[Timer]
OnCalendar=daily
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target

# Enable and start
sudo systemctl enable backup.timer
sudo systemctl start backup.timer

# Check status
sudo systemctl list-timers
```

## Recovery Procedures

### Restore Full System

```bash
# List backup contents
tar -tzf backup_20240101_020000.tar.gz | head -20

# Restore to specific directory
mkdir /restore
tar -xzf backup_20240101_020000.tar.gz -C /restore

# Restore to original location (careful!)
sudo tar -xzf backup_20240101_020000.tar.gz -C /
```

### Restore Specific Files

```bash
# List files in backup
tar -tzf backup.tar.gz | grep filename

# Extract specific file
tar -xzf backup.tar.gz path/to/file

# Extract to different location
tar -xzf backup.tar.gz -C /restore path/to/file
```

### Restore from Rsync

```bash
# List backup contents
ls -la /backup/data/

# Restore specific file
cp /backup/data/file.txt /home/user/data/

# Restore entire directory
rsync -av /backup/data/ /home/user/data/
```

### Restore Docker Container

```bash
# Restore container volume
docker run --rm -v container_volume:/data \
  -v $(pwd):/backup \
  ubuntu tar xzf /backup/container_backup.tar.gz -C /

# Restore container image
docker load < image_backup.tar.gz

# Restore Docker Compose
tar -xzf docker-compose_backup.tar.gz
docker-compose up -d
```

## Testing and Verification

### Verify Backup Integrity

```bash
# Test tar archive
tar -tzf backup.tar.gz > /dev/null && echo "OK" || echo "CORRUPTED"

# Test with verbose output
tar -tzf backup.tar.gz | wc -l

# Check file sizes
tar -tzf backup.tar.gz | head -20

# Verify checksums
sha256sum backup.tar.gz > backup.tar.gz.sha256
sha256sum -c backup.tar.gz.sha256
```

### Test Restore Process

**Monthly Restore Test:**

1. Restore to test directory
2. Verify file integrity
3. Check file permissions
4. Verify data completeness
5. Document results

```bash
# Test restore script
#!/bin/bash
BACKUP_FILE="backup_latest.tar.gz"
TEST_DIR="/tmp/restore_test"

mkdir -p $TEST_DIR
tar -xzf $BACKUP_FILE -C $TEST_DIR

# Verify
if [ -d "$TEST_DIR/home" ]; then
    echo "Restore test PASSED"
else
    echo "Restore test FAILED"
    exit 1
fi

# Cleanup
rm -rf $TEST_DIR
```

### Monitor Backup Success

```bash
# Create monitoring script
#!/bin/bash
BACKUP_DIR="/mnt/backup"
THRESHOLD_DAYS=2

# Check if recent backup exists
LATEST=$(find $BACKUP_DIR -name "backup_*.tar.gz" -type f -printf '%T@\n' | sort -rn | head -1)
CURRENT=$(date +%s)
DIFF=$(( ($CURRENT - $LATEST) / 86400 ))

if [ $DIFF -gt $THRESHOLD_DAYS ]; then
    echo "WARNING: No recent backup found!"
    # Send alert
else
    echo "Backup is current"
fi
```

## Backup Storage

### Local Storage

**Advantages:**
- Fast access
- No bandwidth limitations
- No recurring costs

**Disadvantages:**
- Vulnerable to local disasters
- Limited capacity
- Single point of failure

**Best for:** Incremental/frequent backups

### External Storage

**Advantages:**
- Portable
- Can be stored off-site
- Relatively inexpensive

**Disadvantages:**
- Can be lost or damaged
- Limited capacity
- Manual management

**Best for:** Full backups, long-term storage

### Network Storage (NAS)

**Advantages:**
- Centralized storage
- Automatic backups
- Redundancy options

**Disadvantages:**
- Initial cost
- Network dependent
- Requires maintenance

**Best for:** Multi-device backup, RAID redundancy

### Cloud Storage

**Advantages:**
- Off-site protection
- Scalable
- Automatic sync

**Disadvantages:**
- Recurring costs
- Bandwidth limitations
- Privacy concerns
- Internet dependent

**Best for:** Off-site backup, disaster recovery

### Backup Storage Setup

```bash
# Mount external drive
sudo mkdir -p /mnt/external
sudo mount /dev/sdb1 /mnt/external

# Make permanent
sudo nano /etc/fstab
# Add: /dev/sdb1 /mnt/external ext4 defaults 0 2

# Set permissions
sudo chown -R $USER:$USER /mnt/external

# Create backup directory
mkdir -p /mnt/external/backups

# Test backup
tar -czf /mnt/external/backups/test_backup.tar.gz /home
```

## Disaster Recovery

### Disaster Recovery Plan

1. **Identify Critical Systems**
   - Essential services
   - Critical data
   - Recovery time objective (RTO)
   - Recovery point objective (RPO)

2. **Document Procedures**
   - System configuration
   - Service dependencies
   - Recovery steps
   - Contact information

3. **Test Regularly**
   - Quarterly full recovery test
   - Document issues
   - Update procedures

4. **Maintain Off-Site Backup**
   - Store backup away from server
   - Test restoration from off-site
   - Keep documentation with backup

### System Recovery Steps

```bash
# 1. Boot from Ubuntu live USB
# 2. Connect to network
# 3. Mount backup storage
sudo mount /dev/sdb1 /mnt/backup

# 4. Restore system
sudo tar -xzf /mnt/backup/full_backup.tar.gz -C /

# 5. Verify restoration
ls -la /home
docker ps

# 6. Reboot
sudo reboot
```

### Quick Recovery Checklist

- [ ] Boot from recovery media
- [ ] Access backup storage
- [ ] Verify backup integrity
- [ ] Restore system files
- [ ] Restore Docker containers
- [ ] Verify services running
- [ ] Test functionality
- [ ] Document recovery time

## Backup Monitoring

### Automated Alerts

```bash
# Create alert script
#!/bin/bash
BACKUP_DIR="/mnt/backup"
EMAIL="admin@example.com"

# Check backup age
LATEST=$(find $BACKUP_DIR -name "backup_*.tar.gz" -type f -printf '%T@\n' | sort -rn | head -1)
CURRENT=$(date +%s)
AGE=$(( ($CURRENT - $LATEST) / 3600 ))

if [ $AGE -gt 25 ]; then
    echo "Backup is $AGE hours old" | mail -s "Backup Alert" $EMAIL
fi

# Check backup size
SIZE=$(du -sh $BACKUP_DIR | cut -f1)
echo "Backup directory size: $SIZE"
```

### Backup Dashboard

```bash
# Create status script
#!/bin/bash
BACKUP_DIR="/mnt/backup"

echo "=== Backup Status ==="
echo "Latest backup:"
ls -lh $BACKUP_DIR/backup_*.tar.gz | tail -1
echo ""
echo "Total backups:"
ls -1 $BACKUP_DIR/backup_*.tar.gz | wc -l
echo ""
echo "Total size:"
du -sh $BACKUP_DIR
echo ""
echo "Disk usage:"
df -h $BACKUP_DIR
```

## Backup Best Practices

1. **Test Regularly:** Monthly restore tests
2. **Document Everything:** Procedures, locations, contacts
3. **Automate:** Scheduled backups reduce human error
4. **Verify:** Check backup integrity regularly
5. **Diversify:** Multiple backup methods and locations
6. **Encrypt:** Protect sensitive backup data
7. **Monitor:** Alert on backup failures
8. **Update:** Keep backup procedures current
9. **Off-Site:** At least one copy away from server
10. **Practice:** Regular disaster recovery drills

---

**Last Updated:** June 2026
