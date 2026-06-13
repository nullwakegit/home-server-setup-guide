# Hardware Troubleshooting Guide

Common hardware issues and their solutions.

## Boot Issues

### Server Won't Power On

**Symptoms:** No lights, fans, or sounds when power button is pressed

**Diagnosis:**

```bash
# Check power supply (if you can access it)
# Look for LED indicator on PSU
# Listen for fan noise

# Check power outlet
# Try different outlet or power strip
```

**Solutions:**

1. **Check Power Connection**
   - Verify power cable is firmly connected to PSU
   - Check wall outlet with another device
   - Try different power outlet

2. **Check Power Supply**
   - Verify PSU is switched on (rear switch)
   - Check for blown fuse in PSU
   - Try replacing power cable

3. **Check Motherboard**
   - Listen for beep codes
   - Check for LED indicators
   - Reseat RAM and CPU (if comfortable doing so)

4. **Professional Help**
   - Contact manufacturer support
   - Visit local computer repair shop

### Server Powers On But Won't Boot

**Symptoms:** Fans running, lights on, but no display or boot messages

**Diagnosis:**

```bash
# Listen for beep codes:
# 1 beep = normal
# Continuous beeping = RAM issue
# 1 long, 2 short = video card issue
```

**Solutions:**

1. **Check Display Connection**
   - Verify monitor is powered on
   - Check HDMI/DisplayPort cable connection
   - Try different display cable
   - Try different monitor

2. **Reseat Components**
   - Power off and unplug
   - Remove and reseat RAM
   - Remove and reseat CPU cooler
   - Check for loose cables

3. **Check BIOS**
   - Enter BIOS (F2, F10, or DEL during boot)
   - Check boot device order
   - Reset BIOS to defaults
   - Update BIOS if available

4. **Boot from USB**
   - Create Ubuntu live USB
   - Boot from USB to test system
   - If successful, OS may be corrupted

### Server Boots Slowly

**Symptoms:** Long wait time before Ubuntu login prompt

**Solutions:**

1. **Check for Errors**

```bash
# View boot messages
sudo dmesg | grep -i error

# Check systemd boot time
systemd-analyze

# View slowest services
systemd-analyze blame
```

2. **Disable Unnecessary Services**

```bash
# List services
sudo systemctl list-unit-files --type=service

# Disable service
sudo systemctl disable service_name

# Reboot to test
sudo reboot
```

3. **Check Disk Health**

```bash
# Check for disk errors
sudo smartctl -a /dev/sda

# Run disk check
sudo fsck -n /dev/sda1
```

## Storage Issues

### Drive Not Detected

**Symptoms:** New drive doesn't appear in `lsblk` or file manager

**Solutions:**

1. **Check Physical Connection**
   - Power off server
   - Verify SATA/NVMe cable is connected
   - Try different SATA port
   - Try different cable

2. **Check BIOS**
   - Enter BIOS
   - Verify drive is detected
   - Enable AHCI mode if needed
   - Update BIOS

3. **Check in Linux**

```bash
# List all drives
sudo lsblk

# Check dmesg for errors
sudo dmesg | tail -20

# Try to detect new drive
sudo hdparm -i /dev/sdb
```

### Drive Making Noise

**Symptoms:** Clicking, beeping, or grinding sounds from drive

**Warning:** This indicates potential drive failure

**Solutions:**

1. **Backup Data Immediately**

```bash
# Create full backup
sudo dd if=/dev/sdb of=/mnt/backup/drive_image.img bs=4M status=progress
```

2. **Check Drive Health**

```bash
# Install smartmontools
sudo apt install smartmontools

# Check drive status
sudo smartctl -a /dev/sdb

# Run self-test
sudo smartctl -t short /dev/sdb
```

3. **Replace Drive**

If SMART indicates failure, replace the drive immediately.

### Drive Not Mounting

**Symptoms:** Drive detected but won't mount or shows permission errors

**Solutions:**

1. **Manual Mount**

```bash
# Create mount point
sudo mkdir -p /mnt/storage

# Mount drive
sudo mount /dev/sdb1 /mnt/storage

# Check mount
mount | grep sdb
```

2. **Check Filesystem**

```bash
# Check filesystem type
sudo blkid /dev/sdb1

# Check for errors
sudo fsck -n /dev/sdb1

# Repair filesystem (use carefully)
sudo fsck -y /dev/sdb1
```

3. **Fix Permissions**

```bash
# Check current permissions
ls -la /mnt/storage

# Change ownership
sudo chown -R $USER:$USER /mnt/storage

# Set permissions
sudo chmod 755 /mnt/storage
```

### Out of Disk Space

**Symptoms:** "No space left on device" errors

**Solutions:**

1. **Find Space Hogs**

```bash
# Find largest directories
du -sh /* | sort -rh

# Find largest files
find / -type f -size +1G 2>/dev/null

# Check specific directory
du -sh /home/*
```

2. **Clean Up**

```bash
# Clean package cache
sudo apt clean
sudo apt autoclean

# Remove old logs
sudo journalctl --vacuum=30d

# Remove Docker unused images
docker image prune -a

# Remove old backups
find /backups -mtime +30 -delete
```

3. **Add Storage**

```bash
# Mount additional drive
sudo mount /dev/sdc1 /mnt/new-storage

# Move data
sudo mv /home/data /mnt/new-storage/

# Update mount points
sudo nano /etc/fstab
```

## Memory Issues

### High Memory Usage

**Symptoms:** System slow, "out of memory" errors

**Solutions:**

1. **Identify Memory Hogs**

```bash
# View memory usage
free -h

# List processes by memory
ps aux --sort=-%mem | head -20

# Check Docker containers
docker stats

# Check for memory leaks
valgrind --leak-check=full ./program
```

2. **Reduce Memory Usage**

```bash
# Restart high-memory service
sudo systemctl restart service_name

# Limit container memory
docker update --memory 2g container_name

# Disable unnecessary services
sudo systemctl disable service_name
```

3. **Add Memory**

If consistently out of memory, consider upgrading RAM.

### Memory Errors

**Symptoms:** Random crashes, data corruption, error messages mentioning memory

**Solutions:**

1. **Test RAM**

```bash
# Install memtest
sudo apt install memtest86+

# Reboot and select memtest from GRUB menu
# Let it run for at least 8 hours
```

2. **Check Kernel Messages**

```bash
# Look for memory errors
sudo dmesg | grep -i memory

# Check for ECC errors
sudo dmesg | grep -i ecc
```

3. **Replace RAM**

If errors detected, replace the faulty RAM module.

## CPU Issues

### High CPU Usage

**Symptoms:** Fans loud, system slow, high temperature

**Solutions:**

1. **Identify CPU Hogs**

```bash
# View CPU usage
top

# Monitor in real-time
watch -n 1 'ps aux | sort -nrk 3,3 | head -20'

# Check Docker CPU usage
docker stats
```

2. **Reduce CPU Load**

```bash
# Kill process
kill -9 PID

# Restart service
sudo systemctl restart service_name

# Limit container CPU
docker update --cpus 1.5 container_name
```

3. **Check for Malware**

```bash
# Install ClamAV
sudo apt install clamav

# Update virus definitions
sudo freshclam

# Scan system
sudo clamscan -r /home
```

### High Temperature

**Symptoms:** CPU throttling, automatic shutdown, error messages

**Solutions:**

1. **Check Temperature**

```bash
# Install lm-sensors
sudo apt install lm-sensors

# Detect sensors
sudo sensors-detect

# View temperatures
sensors
```

2. **Improve Cooling**

- Clean dust from heatsink and fans
- Ensure adequate case ventilation
- Check thermal paste on CPU
- Upgrade to better CPU cooler

3. **Reduce Load**

```bash
# Limit CPU frequency
sudo apt install cpufrequtils

# Set power profile
sudo cpupower frequency-set -g powersave

# Monitor temperature
watch -n 1 sensors
```

## Thermal Issues

### Server Overheating

**Symptoms:** Automatic shutdown, thermal warnings, slow performance

**Solutions:**

1. **Check Temperatures**

```bash
# Install and run sensors
sudo apt install lm-sensors
sensors

# Monitor continuously
watch -n 1 sensors
```

2. **Improve Airflow**

- Ensure adequate case ventilation
- Clean dust filters
- Position server in cool location
- Add additional case fans if needed

3. **Reduce Heat Output**

- Disable unnecessary services
- Reduce CPU frequency
- Limit Docker container resources
- Upgrade to more efficient PSU

4. **Check Thermal Paste**

If CPU temperature is very high:
- Power off and unplug server
- Remove CPU cooler
- Clean old thermal paste
- Apply new thermal paste
- Reinstall cooler

## Power Supply Issues

### Unstable Power

**Symptoms:** Random shutdowns, data corruption, system crashes

**Solutions:**

1. **Check Power Supply**

```bash
# Monitor power with UPS
# Check for voltage fluctuations

# Test with multimeter
# Measure output voltages
```

2. **Use UPS**

Invest in an Uninterruptible Power Supply to:
- Protect against power surges
- Provide backup power during outages
- Condition power supply

3. **Check Cables**

- Verify all power connections are secure
- Check for damaged cables
- Replace worn cables

4. **Replace PSU**

If PSU is failing, replace it immediately.

## Cooling System Issues

### Fans Not Running

**Symptoms:** No fan noise, high temperatures

**Solutions:**

1. **Check Fan Power**

```bash
# Listen for fan noise
# Check BIOS fan settings
# Verify fan connectors are seated
```

2. **Clean Fans**

- Power off and unplug
- Remove dust from fan blades
- Check for obstructions
- Reinstall and power on

3. **Replace Fans**

If fans are damaged or worn, replace them.

### Loud Fans

**Symptoms:** Excessive fan noise

**Solutions:**

1. **Check Temperature**

```bash
# If temperature is high, improve cooling
sensors
```

2. **Adjust Fan Curves**

```bash
# Enter BIOS
# Adjust fan speed curves
# Set more aggressive cooling if needed
```

3. **Replace Fans**

If fans are damaged or worn out, replace them.

## Monitoring Hardware Health

### Regular Health Checks

```bash
# Check disk health
sudo smartctl -a /dev/sda

# Check memory
free -h

# Check temperature
sensors

# Check CPU
lscpu

# Check overall system
sudo dmidecode
```

### Automated Monitoring

```bash
# Install Netdata for continuous monitoring
wget -O /tmp/netdata-kickstart.sh https://get.netdata.cloud/kickstart.sh
sh /tmp/netdata-kickstart.sh --stable-channel

# Access at http://localhost:19999
```

## When to Seek Professional Help

Contact a professional if:
- Hardware consistently fails despite troubleshooting
- You're uncomfortable opening the server case
- Warranty is still valid and you want to preserve it
- Multiple components appear to be failing
- You need data recovery from failed drive

---

**Last Updated:** June 2026
