# Network Configuration and Setup

Proper network configuration is essential for a functional home server. This guide covers static IPs, DNS, port forwarding, and remote access.

## Table of Contents

1. [Network Basics](#network-basics)
2. [Static IP Assignment](#static-ip-assignment)
3. [DNS Configuration](#dns-configuration)
4. [Firewall Setup](#firewall-setup)
5. [Port Forwarding](#port-forwarding)
6. [Remote Access](#remote-access)
7. [Network Security](#network-security)
8. [Troubleshooting](#troubleshooting)

## Network Basics

### Understanding Your Network

**Router IP:** The gateway for your network (typically 192.168.1.1)

**DHCP:** Automatic IP assignment by router

**Static IP:** Manually assigned IP that doesn't change

**DNS:** Translates domain names to IP addresses

**Port:** Virtual endpoint for network communication

**Firewall:** Security layer controlling network traffic

### Finding Your Network Information

```bash
# Find your IP address
hostname -I

# Find your gateway
ip route show

# Find your DNS servers
cat /etc/resolv.conf

# Find your network interface name
ip link show

# Get detailed network info
ip addr show
```

## Static IP Assignment

### Why Static IP?

A static IP ensures your server is always accessible at the same address. This is essential for:

- Port forwarding
- DNS configuration
- Remote access
- Service discovery

### Method 1: Router DHCP Reservation

Most routers allow DHCP reservation, which is simpler than manual configuration:

1. Log into your router (typically 192.168.1.1)
2. Go to DHCP settings
3. Find your server in the connected devices list
4. Select "Reserve IP" or "DHCP Reservation"
5. Save changes

### Method 2: Ubuntu Netplan Configuration

Configure static IP directly on Ubuntu:

```bash
# Find your network interface
ip link show

# Edit netplan configuration
sudo nano /etc/netplan/00-installer-config.yaml
```

Replace the content with:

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

# Verify
ip addr show
```

### Method 3: Manual /etc/network/interfaces

For systems not using netplan:

```bash
sudo nano /etc/network/interfaces
```

Add:

```
auto eth0
iface eth0 inet static
    address 192.168.1.100
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 8.8.4.4
```

Restart networking:

```bash
sudo systemctl restart networking
```

## DNS Configuration

### Understanding DNS

DNS (Domain Name System) translates human-readable domain names to IP addresses.

### Local DNS Configuration

Configure DNS servers on your server:

```bash
# Edit resolv.conf
sudo nano /etc/resolv.conf
```

Add:

```
nameserver 8.8.8.8
nameserver 8.8.4.4
```

### Using Quad9 (Privacy-Focused)

```
nameserver 9.9.9.9
nameserver 149.112.112.112
```

### Using Cloudflare

```
nameserver 1.1.1.1
nameserver 1.0.0.1
```

### Persistent DNS Configuration

Make DNS changes permanent:

```bash
# Edit netplan config
sudo nano /etc/netplan/00-installer-config.yaml
```

Add nameservers:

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

Apply:

```bash
sudo netplan apply
```

### Local DNS Server (Optional)

Set up a local DNS server for your network:

```bash
# Install dnsmasq
sudo apt install dnsmasq

# Configure
sudo nano /etc/dnsmasq.conf

# Add your local domains
address=/homeserver.local/192.168.1.100
address=/storage.local/192.168.1.100

# Start service
sudo systemctl enable dnsmasq
sudo systemctl start dnsmasq
```

## Firewall Setup

### UFW (Uncomplicated Firewall)

UFW is the recommended firewall for Ubuntu servers.

### Enable Firewall

```bash
# Enable UFW
sudo ufw enable

# Check status
sudo ufw status

# View detailed status
sudo ufw status verbose
```

### Basic Firewall Rules

```bash
# Allow SSH (essential!)
sudo ufw allow 22/tcp

# Allow HTTP
sudo ufw allow 80/tcp

# Allow HTTPS
sudo ufw allow 443/tcp

# Allow specific port
sudo ufw allow 8080/tcp

# Allow port range
sudo ufw allow 5000:5010/tcp

# Allow from specific IP
sudo ufw allow from 192.168.1.50 to any port 22

# Deny specific port
sudo ufw deny 3306/tcp

# Delete rule
sudo ufw delete allow 8080/tcp
```

### View Firewall Rules

```bash
# List all rules
sudo ufw show added

# List with numbers
sudo ufw status numbered

# Reset firewall
sudo ufw reset
```

## Port Forwarding

### Understanding Port Forwarding

Port forwarding allows external traffic to reach services on your internal network.

### Router Port Forwarding

1. Log into your router
2. Go to Port Forwarding settings
3. Create new rule:
   - External Port: 8080
   - Internal IP: 192.168.1.100
   - Internal Port: 8080
   - Protocol: TCP
4. Save and apply

### Common Port Forwarding Examples

| Service | External | Internal | Protocol |
|---------|----------|----------|----------|
| HTTP | 80 | 80 | TCP |
| HTTPS | 443 | 443 | TCP |
| SSH | 2222 | 22 | TCP |
| Plex | 32400 | 32400 | TCP |
| Jellyfin | 8096 | 8096 | TCP |

### Security Considerations

- Never forward port 22 (SSH) to standard port
- Use non-standard ports for sensitive services
- Implement rate limiting
- Use strong authentication
- Monitor access logs

## Remote Access

### SSH Access

Secure Shell (SSH) allows remote command-line access:

```bash
# SSH into server
ssh username@server_ip

# SSH with custom port
ssh -p 2222 username@server_ip

# SSH with key authentication
ssh -i ~/.ssh/id_rsa username@server_ip
```

### SSH Key Authentication

More secure than password authentication:

```bash
# Generate SSH key pair
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa

# Copy public key to server
ssh-copy-id -i ~/.ssh/id_rsa.pub username@server_ip

# Or manually add to server
cat ~/.ssh/id_rsa.pub | ssh username@server_ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

### Disable Password Authentication

For SSH key-only access:

```bash
# Edit SSH config
sudo nano /etc/ssh/sshd_config

# Find and change:
# PasswordAuthentication yes
# to:
# PasswordAuthentication no

# Restart SSH
sudo systemctl restart ssh
```

### VPN Access

Set up a VPN for secure remote access:

```bash
# Install OpenVPN
sudo apt install openvpn

# Generate certificates
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/openvpn/ca.key -out /etc/openvpn/ca.crt

# Configure VPN server
sudo nano /etc/openvpn/server.conf

# Start VPN
sudo systemctl enable openvpn@server
sudo systemctl start openvpn@server
```

## Network Security

### Intrusion Detection

Monitor for unauthorized access attempts:

```bash
# Install fail2ban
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
```

### Network Monitoring

Monitor network traffic:

```bash
# Install nethogs
sudo apt install nethogs

# Monitor traffic by process
sudo nethogs

# Install iftop
sudo apt install iftop

# Monitor bandwidth usage
sudo iftop
```

### DDoS Protection

Implement basic DDoS protection:

```bash
# Limit connections per IP
sudo iptables -A INPUT -p tcp --dport 80 -m limit --limit 25/minute --limit-burst 100 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j DROP

# Save rules
sudo iptables-save | sudo tee /etc/iptables/rules.v4
```

## Troubleshooting

### No Internet Connection

```bash
# Check network interface
ip link show

# Check IP configuration
ip addr show

# Test connectivity
ping 8.8.8.8

# Check routing
ip route show

# Restart networking
sudo systemctl restart networking
```

### Can't Resolve DNS

```bash
# Check DNS configuration
cat /etc/resolv.conf

# Test DNS resolution
nslookup google.com

# Flush DNS cache
sudo systemd-resolve --flush-caches

# Check systemd-resolved status
systemctl status systemd-resolved
```

### Port Forwarding Not Working

```bash
# Verify port is open
sudo ss -tulpn | grep 8080

# Test from external IP
curl http://your_external_ip:8080

# Check firewall rules
sudo ufw status

# Check router port forwarding settings
# (Access router admin panel)

# Monitor traffic
sudo tcpdump -i eth0 port 8080
```

### Slow Network Speed

```bash
# Test network speed
iperf3 -s  # On server
iperf3 -c server_ip  # On client

# Check for packet loss
ping -c 100 8.8.8.8

# Monitor bandwidth
iftop

# Check for network errors
ethtool -S eth0
```

### SSH Connection Issues

```bash
# Check SSH service
sudo systemctl status ssh

# Test SSH connectivity
ssh -v username@server_ip

# Check SSH logs
sudo journalctl -u ssh -n 50

# Verify SSH is listening
sudo ss -tulpn | grep ssh

# Check SSH configuration
sudo sshd -t
```

### Firewall Blocking Traffic

```bash
# Check firewall status
sudo ufw status

# Temporarily disable firewall (for testing)
sudo ufw disable

# Re-enable firewall
sudo ufw enable

# Check specific port
sudo ufw status | grep 8080

# Add rule for port
sudo ufw allow 8080/tcp
```

## Network Best Practices

1. **Use Static IPs:** Ensures consistent connectivity
2. **Implement Firewall:** Protect against unauthorized access
3. **Use SSH Keys:** More secure than passwords
4. **Monitor Traffic:** Watch for unusual activity
5. **Keep Updated:** Regular security patches
6. **Backup Configs:** Save network configuration
7. **Document Changes:** Keep notes of modifications
8. **Test Regularly:** Verify connectivity and performance

## Next Steps

1. [Implement Security Best Practices](../docs/best-practices/security.md)
2. [Set Up Monitoring](../docs/best-practices/maintenance.md)
3. [Plan Backups](../docs/best-practices/backup-recovery.md)

---

**Last Updated:** June 2026
