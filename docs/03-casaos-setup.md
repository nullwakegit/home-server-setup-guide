# CasaOS Installation and Configuration

CasaOS is a user-friendly home server operating system that simplifies Docker container management through an intuitive web interface.

## Table of Contents

1. [CasaOS Overview](#casaos-overview)
2. [Installation](#installation)
3. [Initial Configuration](#initial-configuration)
4. [Web Interface Guide](#web-interface-guide)
5. [Container Management](#container-management)
6. [Storage Configuration](#storage-configuration)
7. [Backup and Recovery](#backup-and-recovery)
8. [Troubleshooting](#troubleshooting)

## CasaOS Overview

### What is CasaOS?

CasaOS is a lightweight, open-source home server operating system built on Docker. It provides a web-based interface for managing containerized applications without requiring command-line expertise.

### Key Features

**User-Friendly Interface:** Intuitive web dashboard for managing services

**App Store:** Pre-configured applications ready to deploy with one click

**Docker Integration:** Full Docker container management capabilities

**File Management:** Built-in file browser for managing server storage

**System Monitoring:** Real-time monitoring of CPU, RAM, and disk usage

**Backup & Restore:** Integrated backup functionality

**Multi-User Support:** Support for multiple user accounts

## Installation

### System Requirements

**Minimum:** 2 GB RAM, 10 GB storage, 1 GHz processor

**Recommended:** 4 GB RAM, 50 GB storage, 1.5 GHz processor

**Supported Operating Systems:**
- Ubuntu 20.04 LTS and later
- Debian 11 and later
- Raspberry Pi OS

### Installation Steps

#### On Ubuntu/Debian

1. **Open Terminal**

Access your server via SSH or local terminal

2. **Run Installation Script**

```bash
curl -fsSL https://get.casaos.io | sudo bash
```

3. **Wait for Installation**

The script will:
- Install Docker (if not present)
- Install CasaOS and dependencies
- Configure system services
- Display access information

4. **Access CasaOS**

Once installation completes, you'll see output similar to:

```
CasaOS is running at: http://192.168.1.100:80
```

Open your browser and navigate to this address.

5. **Initial Setup**

- Create an admin account
- Set system timezone
- Configure network settings
- Complete the setup wizard

### Verifying Installation

```bash
# Check CasaOS status
sudo systemctl status casaos

# Check Docker status
sudo systemctl status docker

# View CasaOS logs
sudo journalctl -u casaos -n 50

# Check if CasaOS is listening
sudo ss -tulpn | grep 80
```

### Troubleshooting Installation

#### Installation Script Fails

```bash
# Check internet connection
ping 8.8.8.8

# Manually install Docker first
curl -fsSL https://get.docker.com | sudo bash

# Then try CasaOS installation again
curl -fsSL https://get.casaos.io | sudo bash
```

#### Port 80 Already in Use

```bash
# Check what's using port 80
sudo lsof -i :80

# If another service is using it, either:
# 1. Stop that service
# 2. Configure CasaOS to use different port
sudo nano /etc/casaos/casaos.conf

# Change port and restart
sudo systemctl restart casaos
```

## Initial Configuration

### First Login

1. Navigate to `http://your_server_ip:80`
2. Create admin account with strong password
3. Set system timezone
4. Configure network settings
5. Complete setup wizard

### System Settings

Access settings from the CasaOS dashboard:

**General Settings:**
- System name
- Timezone
- Language
- Theme (light/dark)

**Network Settings:**
- IP configuration
- DNS settings
- Port configuration

**Storage Settings:**
- Mount points
- Storage paths
- Backup locations

### User Management

Create additional user accounts for family members or services:

1. Go to Settings → Users
2. Click "Add User"
3. Enter username and password
4. Set permissions (Admin or User)
5. Save

## Web Interface Guide

### Dashboard

The main dashboard shows:

**System Status:** CPU, RAM, and disk usage in real-time

**Running Services:** List of active containers

**Recent Activities:** Recent system events

**Quick Actions:** Shortcuts to common tasks

### App Store

Browse and install pre-configured applications:

1. Click "App Store" in the sidebar
2. Browse available applications
3. Click on an app to view details
4. Click "Install" to deploy
5. Configure settings if prompted
6. Monitor installation progress

### Container Management

Manage Docker containers directly:

1. Go to "Containers" section
2. View running containers
3. Start/stop containers
4. View container logs
5. Manage container settings

### File Manager

Navigate and manage server files:

1. Click "Files" in the sidebar
2. Browse directory structure
3. Upload/download files
4. Create directories
5. Edit text files directly

### System Monitor

Monitor system performance:

1. Go to "Monitor" section
2. View real-time CPU usage
3. Monitor RAM usage
4. Check disk I/O
5. View network statistics

## Container Management

### Installing Applications from App Store

CasaOS provides pre-configured applications:

**Popular Applications:**
- Plex (Media Server)
- Jellyfin (Media Server)
- Nextcloud (File Sharing)
- Home Assistant (Home Automation)
- Portainer (Docker Management)
- Transmission (Torrent Client)
- Syncthing (File Sync)

### Installing Custom Docker Images

For applications not in the App Store:

1. Go to Containers → Add Container
2. Enter Docker image name (e.g., `nginx:latest`)
3. Configure ports and volumes
4. Set environment variables
5. Click "Deploy"

### Managing Container Resources

Limit container resource usage:

```bash
# Set memory limit
docker update --memory 2g container_name

# Set CPU limit
docker update --cpus 1.5 container_name

# View resource usage
docker stats
```

### Container Logs

View container logs for debugging:

1. Go to Containers
2. Click on container name
3. View logs in real-time
4. Download logs for analysis

### Backup Container Configuration

Export container configuration:

```bash
# Export container as image
docker commit container_name my-backup:latest

# Save image to file
docker save my-backup:latest | gzip > my-backup.tar.gz

# Transfer to safe location
scp my-backup.tar.gz user@backup-server:/backups/
```

## Storage Configuration

### Adding Storage Devices

Mount additional storage devices:

1. Go to Settings → Storage
2. Click "Add Storage"
3. Select device
4. Choose mount point
5. Configure permissions
6. Save

### Creating Volumes

Create Docker volumes for persistent data:

```bash
# Create volume
docker volume create my-storage

# List volumes
docker volume ls

# Inspect volume
docker volume inspect my-storage

# Mount volume in container
docker run -v my-storage:/data image_name
```

### Storage Monitoring

Monitor storage usage:

1. Go to Monitor → Storage
2. View disk usage by partition
3. Check available space
4. Identify large files/directories

### Expanding Storage

If running out of space:

1. **Add New Drive**

Connect new storage device and mount it

2. **Move Data**

```bash
# Move container data to new location
docker volume create --driver local --opt type=none --opt o=bind --opt device=/mnt/new-storage my-new-volume
```

3. **Clean Up**

Remove unused containers and images:

```bash
# Remove unused images
docker image prune -a

# Remove unused volumes
docker volume prune

# Remove unused networks
docker network prune
```

## Backup and Recovery

### Automated Backups

Set up automatic backups:

1. Go to Settings → Backup
2. Configure backup schedule
3. Select backup destination
4. Enable automatic backups

### Manual Backup

Create manual backups:

1. Go to Settings → Backup
2. Click "Backup Now"
3. Choose backup location
4. Wait for completion
5. Verify backup file

### Backup Strategy

Implement 3-2-1 backup strategy:

- **3 Copies:** Original + 2 backups
- **2 Media Types:** Local + external storage
- **1 Off-Site:** At least one copy off-site

### Restore from Backup

Restore system from backup:

1. Go to Settings → Backup
2. Click "Restore"
3. Select backup file
4. Confirm restoration
5. Wait for completion
6. Verify system

### Backup Containers

Backup individual container data:

```bash
# Backup container volume
docker run --rm --volumes-from container_name -v $(pwd):/backup ubuntu tar czf /backup/container_backup.tar.gz /data

# Restore from backup
docker run --rm --volumes-to container_name -v $(pwd):/backup ubuntu tar xzf /backup/container_backup.tar.gz -C /
```

## Troubleshooting

### CasaOS Won't Start

```bash
# Check service status
sudo systemctl status casaos

# View error logs
sudo journalctl -u casaos -n 100

# Restart service
sudo systemctl restart casaos

# Check if port is available
sudo ss -tulpn | grep 80
```

### Can't Access Web Interface

```bash
# Verify CasaOS is running
sudo systemctl status casaos

# Check firewall
sudo ufw status

# Allow port 80
sudo ufw allow 80/tcp

# Check network connectivity
ping your_server_ip

# Try localhost if on same machine
curl http://localhost:80
```

### Container Won't Start

```bash
# Check container logs
docker logs container_name

# Verify image exists
docker images

# Check resource availability
docker stats

# Try running with verbose output
docker run -it --rm image_name /bin/bash
```

### Storage Issues

```bash
# Check disk space
df -h

# Find large files
du -sh /* | sort -rh

# Check volume status
docker volume ls

# Inspect volume
docker volume inspect volume_name

# Remove unused volumes
docker volume prune
```

### Performance Issues

```bash
# Monitor system resources
top

# Check Docker resource usage
docker stats

# Limit container resources
docker update --memory 2g --cpus 1.5 container_name

# Check I/O performance
iostat -x 1 5
```

### Network Issues

```bash
# Check network connectivity
ping 8.8.8.8

# Check DNS resolution
nslookup google.com

# View network configuration
ip addr show

# Check container network
docker network ls
docker network inspect bridge
```

### Backup Issues

```bash
# Check backup directory permissions
ls -la /backup/

# Verify backup file integrity
tar -tzf backup_file.tar.gz | head

# Check available disk space
df -h

# View backup logs
sudo journalctl -u casaos-backup -n 50
```

## Advanced Configuration

### Docker Compose Integration

Use Docker Compose with CasaOS:

1. Create `docker-compose.yml` file
2. Place in CasaOS directory
3. Deploy via Portainer or command line

```bash
# Deploy stack
docker-compose -f docker-compose.yml up -d

# View status
docker-compose ps

# View logs
docker-compose logs -f
```

### Environment Variables

Set environment variables for containers:

1. Go to Container settings
2. Click "Environment Variables"
3. Add key-value pairs
4. Save and restart container

### Port Mapping

Configure port forwarding:

1. Go to Container settings
2. Click "Ports"
3. Map container port to host port
4. Save changes

### Volume Mounting

Mount directories in containers:

1. Go to Container settings
2. Click "Volumes"
3. Select host directory
4. Set container mount point
5. Save

## Next Steps

1. [Configure Network Access](../docs/04-network-setup.md)
2. [Implement Security](../docs/best-practices/security.md)
3. [Set Up Monitoring](../docs/best-practices/maintenance.md)
4. [Plan Backups](../docs/best-practices/backup-recovery.md)

---

**Last Updated:** June 2026
