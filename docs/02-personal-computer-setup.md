# Personal Computer Home Server Setup

This guide covers setting up a home server on a personal computer, including dual-boot configurations and single OS installations.

## Table of Contents

1. [Hardware Assessment](#hardware-assessment)
2. [Dual-Boot Configuration](#dual-boot-configuration)
3. [Ubuntu Server Installation](#ubuntu-server-installation)
4. [Partition Management](#partition-management)
5. [Service Configuration](#service-configuration)
6. [Power Management](#power-management)
7. [Troubleshooting](#troubleshooting)

## Hardware Assessment

### Evaluating Your Current Hardware

Before converting your personal computer into a home server, assess its capabilities:

**CPU:** Check your processor's specifications. Older CPUs may not be suitable for running multiple services simultaneously. Use `lscpu` on Linux to view CPU information.

**RAM:** Minimum 8 GB for basic services, 16 GB recommended for multiple services. Check available RAM with `free -h`.

**Storage:** Ensure you have adequate space for both your operating system and services. A minimum 256 GB SSD is recommended.

**Power Supply:** Verify your power supply can handle continuous operation. Look for 80+ Bronze certification minimum.

**Cooling:** Check that your case has adequate ventilation for 24/7 operation.

### Hardware Upgrade Recommendations

If your hardware is limited, consider these upgrades:

**RAM Upgrade:** Most cost-effective upgrade. Adding 8-16 GB RAM significantly improves performance.

**SSD Addition:** Add an NVMe SSD for faster service performance without replacing existing drives.

**Cooling Upgrade:** Better case fans or aftermarket CPU cooler for improved thermal performance.

**Power Supply:** Upgrade to a higher capacity, more efficient PSU if planning 24/7 operation.

## Dual-Boot Configuration

### Planning Your Partitions

Dual-boot requires careful partition planning. Here's a recommended layout:

**Windows Partition:** 100-200 GB (depending on your needs)
**Ubuntu Partition:** 100-500 GB (depending on services)
**Shared Storage:** Remaining space (optional, for shared files)

### Pre-Installation Steps

1. **Backup Your Data**

Before any partitioning, back up all important data:

```bash
# On Windows, use built-in backup or third-party tools
# Recommended: Macrium Reflect Free, AOMEI Backupper

# Verify backup is complete and accessible
```

2. **Disable Fast Startup (Windows)**

Fast Startup can interfere with dual-boot:

```
Settings → System → Power & sleep → Additional power settings
→ Choose what the power button does → Change settings that are currently unavailable
→ Uncheck "Turn on fast startup"
```

3. **Disable Secure Boot (BIOS)**

Some systems require Secure Boot disabled for Linux:

```
Restart computer and enter BIOS (F2, F10, or DEL during boot)
Navigate to Security settings
Disable Secure Boot
Save and exit
```

### Creating Installation Media

#### For Ubuntu

```bash
# Download Ubuntu Server ISO
# Visit: https://ubuntu.com/download/server

# Create bootable USB on Linux
sudo dd if=ubuntu-server.iso of=/dev/sdX bs=4M status=progress
sync

# Create bootable USB on Windows
# Use Balena Etcher (https://www.balena.io/etcher/)
```

### Shrinking Windows Partition

Reduce your Windows partition to make room for Ubuntu:

1. **Open Disk Management**

Press `Win + X` and select "Disk Management"

2. **Locate Your Main Drive**

Find the partition with Windows installed (usually C:)

3. **Shrink Volume**

Right-click the partition → "Shrink Volume"

Enter the amount to shrink (e.g., 200000 MB for 200 GB)

Click "Shrink"

4. **Verify Unallocated Space**

You should now see unallocated space in Disk Management

### Installing Ubuntu Alongside Windows

1. **Boot from USB**

Insert the Ubuntu installation USB and restart your computer. Press F12 or ESC during boot to access the boot menu. Select your USB drive.

2. **Start Installation**

Select "Install Ubuntu Server"

3. **Network Configuration**

Choose your network interface and configure DHCP or static IP

4. **Disk Configuration**

When prompted for disk configuration, select "Manual" to use the unallocated space you created

5. **Partition Setup**

Create the following partitions in the unallocated space:

- **Boot Partition:** 1 GB (ext4, mount at /boot)
- **Root Partition:** Remaining space (ext4, mount at /)

6. **Complete Installation**

Follow the wizard to complete installation. When prompted for bootloader location, ensure it's set to install on the main disk (not the Windows partition).

7. **Reboot**

After installation completes, remove the USB drive and reboot. You should see a GRUB menu allowing you to choose between Windows and Ubuntu.

## Ubuntu Server Installation

### Initial Setup

After Ubuntu installation completes:

```bash
# Update system
sudo apt update
sudo apt upgrade -y

# Install essential tools
sudo apt install -y curl wget git htop net-tools vim

# Install SSH server (if not already installed)
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh

# Find your server's IP
hostname -I
```

### User Configuration

Create a dedicated user for server management:

```bash
# Create new user
sudo useradd -m -s /bin/bash serveradmin

# Add to sudo group
sudo usermod -aG sudo serveradmin

# Set password
sudo passwd serveradmin

# Switch to new user
su - serveradmin
```

### Hostname and Network

Set a meaningful hostname:

```bash
# Edit hostname
sudo hostnamectl set-hostname homeserver

# Verify
hostname
```

Configure static IP:

```bash
# Find your network interface
ip link show

# Edit netplan configuration
sudo nano /etc/netplan/00-installer-config.yaml
```

Add this configuration (adjust for your network):

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

Apply changes:

```bash
sudo netplan apply
```

## Partition Management

### Understanding Your Partitions

View all partitions:

```bash
# List partitions
sudo lsblk

# Detailed partition info
sudo fdisk -l

# Filesystem usage
df -h
```

### Adding Storage

If you have additional drives for storage:

```bash
# Create mount point
sudo mkdir -p /mnt/storage

# Format drive (replace sdX1 with your drive)
sudo mkfs.ext4 /dev/sdX1

# Mount drive
sudo mount /dev/sdX1 /mnt/storage

# Make permanent by editing fstab
sudo nano /etc/fstab
```

Add this line:

```
/dev/sdX1 /mnt/storage ext4 defaults 0 2
```

### Monitoring Disk Space

Monitor disk usage regularly:

```bash
# Check disk usage
df -h

# Check directory sizes
du -sh /home/*

# Find large files
find / -type f -size +1G 2>/dev/null

# Set up alerts for low disk space
sudo apt install duf
duf
```

## Service Configuration

### Docker Installation

Install Docker for running containerized services:

```bash
# Install Docker
curl -fsSL https://get.docker.com | sudo bash

# Add user to docker group
sudo usermod -aG docker $USER

# Apply group changes (logout and login, or use)
newgrp docker

# Verify installation
docker --version
docker run hello-world
```

### CasaOS Installation

CasaOS provides a web interface for managing services:

```bash
# Install CasaOS
curl -fsSL https://get.casaos.io | sudo bash

# Access CasaOS at: http://your_ip:80
```

### Docker Compose

Install Docker Compose:

```bash
# Install
sudo apt install docker-compose

# Verify
docker-compose --version
```

## Power Management

### Handling Shutdown and Sleep

Since you're using a personal computer, manage power states carefully:

### Preventing Accidental Sleep

```bash
# Disable sleep mode
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target

# Verify
sudo systemctl status sleep.target
```

### Scheduled Shutdown

If you want the server to shut down at specific times:

```bash
# Create shutdown script
sudo nano /usr/local/bin/scheduled-shutdown.sh
```

Add:

```bash
#!/bin/bash
# Shutdown at 11 PM daily
shutdown -h 23:00
```

Schedule with cron:

```bash
sudo crontab -e

# Add this line (runs at 10:50 PM to give warning)
50 22 * * * /usr/local/bin/scheduled-shutdown.sh
```

### Power Consumption Monitoring

Monitor power usage:

```bash
# Install powertop
sudo apt install powertop

# Run with sudo
sudo powertop

# Generate report
sudo powertop --html=power_report.html
```

### Automatic Restart on Power Restoration

Configure BIOS to automatically restart after power loss:

1. Restart and enter BIOS (F2, F10, or DEL)
2. Look for "Power Management" or similar section
3. Find "Restore on AC Power Loss" or "Power After Power Loss"
4. Set to "On" or "Always On"
5. Save and exit

## Troubleshooting

### Dual-Boot Issues

#### GRUB Menu Not Appearing

If Windows boots directly without showing GRUB menu:

```bash
# Boot into Ubuntu and run
sudo update-grub

# Reboot to verify
sudo reboot
```

#### Can't Boot into Windows

```bash
# Boot into Ubuntu and check GRUB configuration
sudo nano /etc/default/grub

# Ensure GRUB_DISABLE_OS_PROBER is not set to true
# If it is, change to false

# Update GRUB
sudo update-grub

# Reboot
sudo reboot
```

### Storage Issues

#### Drive Not Mounting

```bash
# Check if drive is detected
sudo lsblk

# Try manual mount
sudo mount /dev/sdX1 /mnt/storage

# Check for errors
sudo fsck /dev/sdX1

# If errors found, repair
sudo fsck -y /dev/sdX1
```

#### Permission Denied on Mounted Drive

```bash
# Check permissions
ls -la /mnt/storage

# Change ownership
sudo chown -R $USER:$USER /mnt/storage

# Set permissions
sudo chmod -R 755 /mnt/storage
```

### Performance Issues

#### High CPU Usage

```bash
# Check running processes
top

# Check Docker containers
docker stats

# Check system logs
sudo journalctl -xe

# Monitor in real-time
watch -n 1 'ps aux | sort -nrk 3,3 | head -n 10'
```

#### Slow Disk Performance

```bash
# Check disk I/O
iostat -x 1

# Test disk speed
sudo apt install fio
fio --name=random-read --ioengine=libaio --iodepth=16 --rw=randread --bs=4k --direct=1 --size=1G --numjobs=4 --runtime=60
```

#### Memory Leaks

```bash
# Check memory usage
free -h

# Monitor memory over time
watch -n 1 free -h

# Check for memory leaks in containers
docker stats

# Restart problematic container
docker restart container_name
```

### Network Issues

#### No Internet Connection

```bash
# Check network status
ip addr show

# Check routing
ip route show

# Test connectivity
ping 8.8.8.8

# Restart networking
sudo systemctl restart networking

# Check DNS
cat /etc/resolv.conf
```

#### SSH Connection Issues

```bash
# Check SSH status
sudo systemctl status ssh

# Restart SSH
sudo systemctl restart ssh

# Check SSH logs
sudo journalctl -u ssh -n 50

# Verify SSH is listening
sudo ss -tulpn | grep ssh
```

### Partition Issues

#### Running Out of Space

```bash
# Find space hogs
du -sh /* | sort -rh

# Clean package cache
sudo apt clean
sudo apt autoclean

# Remove old logs
sudo journalctl --vacuum=30d

# Remove Docker unused images
docker image prune -a
```

#### Corrupted Filesystem

```bash
# Check filesystem
sudo fsck -n /dev/sdX1

# Repair filesystem (use -y carefully)
sudo fsck -y /dev/sdX1

# Rebuild filesystem journal
sudo tune2fs -j /dev/sdX1
```

## Best Practices for Personal Computer Servers

1. **Separate Workloads:** Use different user accounts for personal use and server services
2. **Monitor Resources:** Regularly check CPU, RAM, and disk usage
3. **Backup Regularly:** Implement automated backups of server data
4. **Update Frequently:** Keep both Windows and Ubuntu updated
5. **Document Configuration:** Keep notes of your setup for future reference
6. **Use UPS:** Connect to an uninterruptible power supply for protection
7. **Monitor Temperatures:** Keep an eye on CPU and drive temperatures
8. **Plan Upgrades:** Consider hardware upgrades as your needs grow

## Next Steps

1. [Configure Network Access](../docs/04-network-setup.md)
2. [Set Up CasaOS](../docs/03-casaos-setup.md)
3. [Implement Security](../docs/best-practices/security.md)
4. [Plan Backups](../docs/best-practices/backup-recovery.md)

---

**Last Updated:** June 2026
