# Security Best Practices

Essential security measures for your home server.

## Table of Contents

1. [Access Control](#access-control)
2. [Firewall Configuration](#firewall-configuration)
3. [SSH Security](#ssh-security)
4. [System Updates](#system-updates)
5. [Monitoring and Logging](#monitoring-and-logging)
6. [Data Encryption](#data-encryption)
7. [Backup Security](#backup-security)
8. [Network Security](#network-security)

## Access Control

### Strong Passwords

Create strong passwords for all accounts:

```bash
# Generate strong password
openssl rand -base64 32

# Change user password
passwd

# Change root password (if needed)
sudo passwd root
```

**Password Requirements:**
- Minimum 16 characters
- Mix of uppercase, lowercase, numbers, symbols
- No dictionary words
- Unique for each account

### User Permissions

Implement principle of least privilege:

```bash
# Create dedicated user for services
sudo useradd -m -s /bin/bash appuser

# Add to specific groups only
sudo usermod -aG docker appuser

# Verify permissions
id appuser

# Remove unnecessary sudo access
sudo visudo
```

### Disable Root Login

```bash
# Disable root SSH login
sudo nano /etc/ssh/sshd_config

# Change:
# PermitRootLogin yes
# to:
# PermitRootLogin no

# Restart SSH
sudo systemctl restart ssh
```

## Firewall Configuration

### UFW Setup

```bash
# Enable firewall
sudo ufw enable

# Default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH (critical!)
sudo ufw allow 22/tcp

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Check status
sudo ufw status verbose
```

### Rate Limiting

Prevent brute force attacks:

```bash
# Rate limit SSH
sudo ufw limit 22/tcp

# Rate limit HTTP
sudo ufw limit 80/tcp
sudo ufw limit 443/tcp
```

### Logging

Enable firewall logging:

```bash
# Enable logging
sudo ufw logging on

# Set logging level
sudo ufw logging medium

# View logs
sudo tail -f /var/log/ufw.log
```

## SSH Security

### SSH Key Authentication

More secure than passwords:

```bash
# Generate SSH key
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "homeserver"

# Copy to server
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server

# Verify key works
ssh -i ~/.ssh/id_ed25519 user@server
```

### Disable Password Authentication

```bash
# Edit SSH config
sudo nano /etc/ssh/sshd_config

# Find and modify:
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
X11Forwarding no
MaxAuthTries 3
MaxSessions 3

# Restart SSH
sudo systemctl restart ssh
```

### Change SSH Port

Reduce automated attacks:

```bash
# Edit SSH config
sudo nano /etc/ssh/sshd_config

# Change port (use 1024-65535)
Port 2222

# Update firewall
sudo ufw allow 2222/tcp
sudo ufw delete allow 22/tcp

# Restart SSH
sudo systemctl restart ssh
```

### SSH Timeout

Disconnect idle sessions:

```bash
# Edit SSH config
sudo nano /etc/ssh/sshd_config

# Add:
ClientAliveInterval 300
ClientAliveCountMax 2

# Restart SSH
sudo systemctl restart ssh
```

## System Updates

### Automatic Security Updates

```bash
# Install unattended-upgrades
sudo apt install unattended-upgrades

# Configure
sudo dpkg-reconfigure -plow unattended-upgrades

# Edit config
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades

# Enable automatic reboot if needed
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "02:00";
```

### Manual Updates

```bash
# Check for updates
sudo apt update

# List available updates
apt list --upgradable

# Install updates
sudo apt upgrade -y

# Full upgrade (may remove packages)
sudo apt full-upgrade -y

# Clean up
sudo apt autoremove
sudo apt autoclean
```

## Monitoring and Logging

### Fail2Ban

Protect against brute force attacks:

```bash
# Install
sudo apt install fail2ban

# Configure
sudo nano /etc/fail2ban/jail.local

# Add:
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 5
findtime = 600
bantime = 3600

# Start service
sudo systemctl enable fail2ban
sudo systemctl start fail2ban

# Check status
sudo fail2ban-client status sshd
```

### System Logging

```bash
# View system logs
sudo journalctl -xe

# View SSH logs
sudo journalctl -u ssh -n 50

# View authentication logs
sudo tail -f /var/log/auth.log

# Search for errors
sudo journalctl --since "1 hour ago" | grep -i error
```

### Audit Logging

```bash
# Install auditd
sudo apt install auditd

# Add audit rules
sudo nano /etc/audit/rules.d/audit.rules

# Add:
-w /etc/passwd -p wa -k passwd_changes
-w /etc/shadow -p wa -k shadow_changes
-w /home -p wa -k home_changes

# Restart auditd
sudo systemctl restart auditd

# View audit logs
sudo ausearch -k passwd_changes
```

## Data Encryption

### Full Disk Encryption

For new installations:

```bash
# During Ubuntu installation, select:
# "Encrypt the new Ubuntu installation for security"

# For existing systems, consider:
# 1. Backup all data
# 2. Reinstall with encryption
# 3. Restore data
```

### Encrypt Specific Directories

```bash
# Install ecryptfs
sudo apt install ecryptfs-utils

# Create encrypted directory
mkdir ~/private
sudo mount -t ecryptfs ~/private ~/private

# Make permanent (advanced)
sudo nano /etc/fstab
```

### File-Level Encryption

```bash
# Install gnupg
sudo apt install gnupg

# Encrypt file
gpg --symmetric --cipher-algo AES256 important_file.txt

# Decrypt file
gpg important_file.txt.gpg
```

## Backup Security

### Encrypt Backups

```bash
# Create encrypted backup
tar czf - /home | gpg --symmetric --cipher-algo AES256 > backup.tar.gz.gpg

# Restore encrypted backup
gpg --decrypt backup.tar.gz.gpg | tar xzf -
```

### Backup Verification

```bash
# Verify backup integrity
tar -tzf backup.tar.gz > /dev/null && echo "Backup OK" || echo "Backup corrupted"

# Test restore
tar -tzf backup.tar.gz | head -20
```

### Secure Backup Storage

- Store backups off-site
- Use encrypted external drives
- Consider cloud backup with encryption
- Verify backup restoration regularly

## Network Security

### VPN Setup

Secure remote access:

```bash
# Install WireGuard
sudo apt install wireguard wireguard-tools

# Generate keys
wg genkey | tee privatekey | wg pubkey > publickey

# Configure
sudo nano /etc/wireguard/wg0.conf

# Start VPN
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```

### Network Segmentation

Isolate services:

```bash
# Create Docker network
docker network create secure-network

# Run container on network
docker run --network secure-network --name app image:latest
```

### Port Security

```bash
# Close all unnecessary ports
sudo ufw default deny incoming

# Only allow required ports
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Verify
sudo ufw status numbered
```

## Security Checklist

- [ ] Change default passwords
- [ ] Disable root login
- [ ] Set up SSH keys
- [ ] Configure firewall
- [ ] Enable automatic updates
- [ ] Install fail2ban
- [ ] Set up monitoring
- [ ] Encrypt sensitive data
- [ ] Encrypt backups
- [ ] Test backup restoration
- [ ] Document security settings
- [ ] Review logs regularly
- [ ] Keep software updated
- [ ] Use strong passwords
- [ ] Enable 2FA where available

## Regular Security Tasks

**Weekly:**
- Review firewall logs
- Check for failed login attempts
- Verify backups completed

**Monthly:**
- Review user accounts
- Check for security updates
- Test backup restoration

**Quarterly:**
- Full security audit
- Update security policies
- Review access logs

## Security Resources

- [Ubuntu Security](https://ubuntu.com/security)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Linux Foundation Security](https://www.linuxfoundation.org/resources/open-source-security/)

---

**Last Updated:** June 2026
