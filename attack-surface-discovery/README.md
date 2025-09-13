# Attack Surface Discovery

## Overview
Attack Surface Discovery maps your network perimeter and identifies internet-facing assets to understand your external attack surface from an attacker's perspective.

## Use Cases
- Identify shadow IT and forgotten assets
- Map cloud infrastructure and domains
- Discover exposed services and applications
- Assess external security posture

## Example Configuration

### Target Setup
```
Target: example.com
Scope: External perimeter scan
Discovery Method: DNS enumeration + Port scanning
```

### Scan Settings
- **Policy**: External Network Scan
- **Discovery**: Ping sweep + Port scan
- **Ports**: Common ports (1-1024) + known services
- **Timing**: Normal (balanced speed/stealth)

## Steps to Follow

1. **Define Scope**
   - Identify domains and IP ranges to scan
   - Obtain proper authorization
   - Document scanning boundaries

2. **Configure Scan**
   - Create new scan in Nessus
   - Select "External Network Scan" template
   - Enter target domains/IPs
   - Configure discovery settings

3. **Execute Scan**
   - Launch the scan
   - Monitor progress
   - Review discovered assets

4. **Analyze Results**
   - Review discovered hosts and services
   - Identify unexpected exposures
   - Document findings

## Sample Output
```
Discovered Assets:
- web.example.com (192.168.1.10) - HTTP/HTTPS
- mail.example.com (192.168.1.20) - SMTP/IMAP
- ftp.example.com (192.168.1.30) - FTP
- Unknown host (192.168.1.40) - SSH (Shadow IT?)
```

## Best Practices
- Start with passive reconnaissance
- Use rate limiting to avoid detection
- Focus on internet-facing assets first
- Regular discovery scans for new assets
- Maintain asset inventory
