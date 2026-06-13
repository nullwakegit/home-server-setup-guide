# Dedicated Home Server Hardware Setup

This guide covers the complete process of setting up a dedicated home server using purpose-built hardware.

## Table of Contents

1. [Hardware Selection](#hardware-selection)
2. [Physical Setup](#physical-setup)
3. [Operating System Installation](#operating-system-installation)
4. [Initial Configuration](#initial-configuration)
5. [Network Setup](#network-setup)
6. [Storage Configuration](#storage-configuration)
7. [Service Installation](#service-installation)
8. [Monitoring & Maintenance](#monitoring--maintenance)

## Hardware Selection

### Choosing Your Dedicated Server

When selecting dedicated home server hardware, consider these factors:

**Power Consumption:** Dedicated servers typically consume 20-200W depending on specifications. Calculate annual electricity costs before purchasing.

**Noise Level:** Look for fanless or low-noise designs if your server will be in a living area. Decibel ratings should be under 30dB for living spaces.

**Expandability:** Consider whether you'll need to upgrade storage or RAM in the future. Some mini PCs have limited upgrade options.

**Cooling:** Ensure adequate ventilation. Dedicated servers often have better thermal design than personal computers.

**Reliability:** Check MTBF (Mean Time Between Failures) ratings. Dedicated hardware typically has higher reliability ratings.

### Recommended Configurations

#### Budget Option (Under $300 CAD)

- **Device:** Beelink SER5 Pro or similar mini PC
- **CPU:** AMD Ryzen 5 5500U
- **RAM:** 16 GB DDR4
- **Storage:** 512 GB NVMe SSD
- **Power:** 15-25W
- **Use Case:** Media streaming, file storage, light services

#### Mid-Range Option ($300-800 CAD)

- **Device:** Intel NUC 11 Pro or QNAP TS-264C2U
- **CPU:** Intel i5-11th Gen or AMD Ryzen 5
- **RAM:** 32 GB DDR4
- **Storage:** 1 TB NVMe SSD + 4 TB HDD
- **Power:** 40-80W
- **Use Case:** Multiple services, light virtualization, databases

#### High-End Option ($800+ CAD)

- **Device:** Synology RS822 or QNAP TS-932PX
- **CPU:** Intel Xeon or AMD Ryzen 7
- **RAM:** 64 GB DDR4
- **Storage:** 2 TB NVMe SSD + 8-16 TB HDD
- **Power:** 100-150W
- **Use Case:** Heavy workloads, transcoding, machine learning

## Physical Setup

### Unboxing and Inspection

1. **Inspect the package** for any visible damage
2. **Check all components** against the packing list
3. **Verify serial numbers** match documentation
4. **Test the unit** in a safe location before permanent installation

### Placement Considerations

**Location Selection:**

- Choose a location with stable ambient temperature (15-25°C ideal)
- Ensure adequate ventilation around the device
- Keep away from direct sunlight
- Avoid high-humidity areas
- Consider proximity to your network equipment
- Ensure easy access for maintenance

**Power Supply:**

- Use a dedicated power outlet
- Consider a UPS (Uninterruptible Power Supply) for protection
- Avoid power strips with other high-draw devices
- Use surge protection

**Network Connection:**

- Use Ethernet for reliable connectivity (not WiFi)
- Consider a managed switch for better network control
- Use quality Ethernet cables (Cat6 or better)

### Cable Management

Organize cables to improve airflow and reduce clutter:

1. Use cable ties or management clips
2. Keep power cables separate from network cables
3. Label all cables for future reference
4. Ensure cables don't obstruct ventilation

## Operating System Installation

### Choosing an Operating System

**Linux (Ubuntu Server):** Recommended for maximum flexibility and cost-effectiveness. Excellent community support and extensive documentation.

**TrueNAS:** Purpose-built for NAS systems. Excellent for storage-focused setups.

**Proxmox:** Ideal if you plan to run virtual machines.

**Proprietary OS:** If using a Synology or QNAP device, use their native operating system.

### Ubuntu Server Installation (Recommended)

#### Prerequisites

- USB drive (8 GB minimum)
- Ubuntu Server ISO image
- Keyboard and monitor for initial setup
- Network connection

#### Installation Steps

1. **Create Installation Media**

Download Ubuntu Server from https://ubuntu.com/download/server

Use Balena Etcher or similar tool to write the ISO to your USB drive:

```bash
# On Linux/Mac
sudo dd if=ubuntu-server.iso of=/dev/sdX bs=4M status=progress
sync

# On Windows, use Balena Etcher (GUI)
```

2. **Boot from USB**

Insert the USB drive and power on the server. Enter the BIOS/UEFI (usually by pressing F2, F10, or DEL during boot) and set USB as the first boot device.

3. **Follow Installation Wizard**

- Select language and keyboard layout
- Choose network interface (use Ethernet)
- Configure network (DHCP is fine for now)
- Set up storage (select the appropriate disk)
- Create a user account
- Enable SSH for remote access
- Select additional packages (Docker is recommended)

4. **Complete Installation**

Allow the installation to complete. This typically takes 10-15 minutes. The system will reboot when finished.

5. **Post-Installation**

```bash
# Update system
sudo apt update
sudo apt upgrade -y

# Install essential tools
sudo apt install -y curl wget git htop net-tools

# Enable SSH (if not already enabled)
sudo systemctl enable ssh
sudo systemctl start ssh

# Find your server's IP address
hostname -I
```

## Initial Configuration

### Network Configuration

#### Static IP Assignment

Assign a static IP to ensure your server is always accessible at the same address:

```bash
# Edit netplan configuration
sudo nano /etc/netplan/00-installer-config.yaml
```

Add the following configuration:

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

Apply the changes:

```bash
sudo netplan apply
```

#### Hostname Configuration

Set a meaningful hostname for your server:

```bash
# Edit hostname
sudo hostnamectl set-hostname homeserver

# Verify
hostname
```

### User and Permissions

Create a dedicated user for server management:

```bash
# Create new user
sudo useradd -m -s /bin/bash serveradmin

# Add to sudo group
sudo usermod -aG sudo serveradmin

# Set password
sudo passwd serveradmin
```

### Firewall Configuration

Enable and configure the firewall:

```bash
# Enable UFW (Uncomplicated Firewall)
sudo ufw enable

# Allow SSH
sudo ufw allow 22/tcp

# Allow HTTP and HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Check status
sudo ufw status
```

### Time Synchronization

Ensure accurate time synchronization:

```bash
# Check NTP status
timedatectl

# Enable NTP if not already enabled
sudo timedatectl set-ntp true
```

## Storage Configuration

### Understanding Your Storage

Dedicated servers often come with multiple storage options:

**NVMe SSD:** Fast storage for operating system and frequently accessed data. Typical speed: 3,000-7,000 MB/s

**SATA SSD:** Slower than NVMe but still fast. Good for databases. Typical speed: 500-600 MB/s

**HDD:** Large capacity, slower speed. Ideal for bulk storage. Typical speed: 100-200 MB/s

### Mounting Additional Storage

If your server has additional drives:

```bash
# List all drives
sudo lsblk

# Create partition (if needed)
sudo fdisk /dev/sdb

# Format the drive
sudo mkfs.ext4 /dev/sdb1

# Create mount point
sudo mkdir -p /mnt/storage

# Mount the drive
sudo mount /dev/sdb1 /mnt/storage

# Make permanent by editing fstab
sudo nano /etc/fstab
```

Add this line to `/etc/fstab`:

```
/dev/sdb1 /mnt/storage ext4 defaults 0 2
```

### RAID Configuration (Optional)

For redundancy, consider RAID:

```bash
# Install mdadm
sudo apt install mdadm

# Create RAID 1 (mirroring)
sudo mdadm --create --verbose /dev/md0 --level=1 --raid-devices=2 /dev/sdb1 /dev/sdc1

# Format and mount
sudo mkfs.ext4 /dev/md0
sudo mount /dev/md0 /mnt/raid-storage
```

## Service Installation

### Docker Installation

Docker is essential for running containerized services:

```bash
# Install Docker
curl -fsSL https://get.docker.com | sudo bash

# Add user to docker group
sudo usermod -aG docker $USER

# Verify installation
docker --version
docker run hello-world
```

### CasaOS Installation

CasaOS provides a user-friendly interface for managing Docker containers:

```bash
# Install CasaOS
curl -fsSL https://get.casaos.io | sudo bash

# Access CasaOS
# Open browser and navigate to: http://your_server_ip:80
```

### Docker Compose

Install Docker Compose for managing multi-container applications:

```bash
# Install Docker Compose
sudo apt install docker-compose

# Verify installation
docker-compose --version
```

## Monitoring & Maintenance

### System Monitoring

#### Using Cockpit (Recommended)

Cockpit provides a web-based system management interface:

```bash
# Install Cockpit
sudo apt install cockpit

# Start the service
sudo systemctl start cockpit
sudo systemctl enable cockpit

# Access at: https://your_server_ip:9090
```

#### Using Netdata

Netdata provides real-time performance monitoring:

```bash
# Install Netdata
wget -O /tmp/netdata-kickstart.sh https://get.netdata.cloud/kickstart.sh
sh /tmp/netdata-kickstart.sh --stable-channel --disable-telemetry

# Access at: http://your_server_ip:19999
```

### Regular Maintenance Tasks

**Weekly:**
- Check system logs for errors
- Verify all services are running
- Monitor disk usage

**Monthly:**
- Update system packages
- Review firewall logs
- Check temperature sensors

**Quarterly:**
- Full system backup
- Update Docker images
- Review security settings

### Automated Updates

Enable automatic security updates:

```bash
# Install unattended-upgrades
sudo apt install unattended-upgrades

# Enable automatic updates
sudo dpkg-reconfigure -plow unattended-upgrades

# Check configuration
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

### Backup Strategy

Implement a robust backup strategy:

```bash
# Create backup script
sudo nano /usr/local/bin/backup-server.sh
```

Add the following:

```bash
#!/bin/bash

BACKUP_DIR="/mnt/backup"
DATE=$(date +%Y%m%d_%H%M%S)
SOURCE_DIR="/home"

# Create backup
tar -czf "$BACKUP_DIR/backup_$DATE.tar.gz" "$SOURCE_DIR"

# Keep only last 7 backups
find "$BACKUP_DIR" -name "backup_*.tar.gz" -mtime +7 -delete

echo "Backup completed: $DATE"
```

Make it executable and schedule with cron:

```bash
sudo chmod +x /usr/local/bin/backup-server.sh

# Edit crontab
sudo crontab -e

# Add this line to run backup daily at 2 AM
0 2 * * * /usr/local/bin/backup-server.sh
```

## Common Issues and Solutions

### Server Won't Boot

**Problem:** Server doesn't start after power on

**Solutions:**
1. Check power cable and outlet
2. Verify power supply is functioning
3. Check BIOS settings
4. Try booting from recovery media
5. Contact manufacturer support

### Network Not Detected

**Problem:** Server can't connect to network

**Solutions:**
1. Verify Ethernet cable is connected
2. Check network configuration: `ip addr show`
3. Restart networking: `sudo systemctl restart networking`
4. Check BIOS for network boot options
5. Verify router is functioning

### Storage Not Detected

**Problem:** Additional drives not showing up

**Solutions:**
1. Check BIOS to ensure drives are detected
2. Verify cables are properly connected
3. Use `sudo lsblk` to see all drives
4. Check for hardware conflicts
5. Try different SATA ports

### High CPU Usage

**Problem:** Server running slowly or fans loud

**Solutions:**
1. Check running processes: `top`
2. Look for runaway processes
3. Check Docker container resource usage: `docker stats`
4. Review system logs: `sudo journalctl -xe`
5. Consider upgrading hardware

## Next Steps

1. [Configure Network Access](../docs/04-network-setup.md)
2. [Set Up Backup & Recovery](../docs/best-practices/backup-recovery.md)
3. [Implement Security Best Practices](../docs/best-practices/security.md)
4. [Deploy Your First Service](../docs/03-casaos-setup.md)

---

**Last Updated:** June 2026
