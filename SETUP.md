# Nessus Professional Setup Guide

## Installation Steps

### 1. Download and Install Nessus
```bash
# Download from Tenable website
wget https://www.tenable.com/downloads/nessus

# Install on Linux
sudo dpkg -i Nessus-<version>-ubuntu1404_amd64.deb

# Start Nessus service
sudo systemctl start nessusd
sudo systemctl enable nessusd
```

### 2. Initial Configuration
1. Open web browser to `https://localhost:8834`
2. Create admin account
3. Enter activation code
4. Wait for plugin updates to complete

### 3. Basic Configuration
- Configure network settings
- Set up user accounts and permissions
- Configure scan policies
- Set up notification settings

## Quick Start Checklist

- [ ] Nessus installed and activated
- [ ] Admin account created
- [ ] Plugins updated
- [ ] Network connectivity verified
- [ ] Target systems identified
- [ ] Scanning permissions obtained
- [ ] Initial scan policy configured

## Common Issues and Solutions

### Plugin Updates Failing
```bash
# Manual plugin update
sudo /opt/nessus/sbin/nessuscli update --all

# Check plugin status
sudo /opt/nessus/sbin/nessuscli fix --secure
```

### Performance Optimization
- Adjust max hosts per scan
- Configure scan timing
- Use distributed scanning for large networks
- Monitor system resources

## Security Considerations

- Use HTTPS for web interface access
- Implement strong authentication
- Restrict network access to scanner
- Regular backup of scan data
- Keep Nessus updated with latest patches
