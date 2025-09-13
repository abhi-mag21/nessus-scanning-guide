# Basic Network Scan

## Overview
Basic Network Scan performs fundamental vulnerability assessment on discovered hosts, checking for common vulnerabilities, misconfigurations, and missing patches with minimal network impact.

## Use Cases
- Initial security assessment
- Regular compliance checks
- Quick vulnerability overview
- Low-impact scanning for production systems

## Example Configuration

### Target Setup
```
Target: 192.168.1.10-50
Scan Type: Basic Network Scan
Port Range: Common ports (1-1024)
Credentials: None (unauthenticated)
```

### Scan Settings
- **Policy**: Basic Network Scan template
- **Port Scanning**: TCP common ports
- **Service Detection**: Enabled
- **Safe Checks**: Enabled (avoid disruptive tests)

## Steps to Follow

1. **Prepare Targets**
   - Identify systems to scan
   - Ensure proper authorization
   - Schedule during maintenance windows

2. **Configure Scan**
   - Select "Basic Network Scan" template
   - Enter target IP addresses/ranges
   - Review scan settings
   - Enable safe checks

3. **Launch Scan**
   - Start the scan
   - Monitor system performance
   - Track scan progress

4. **Review Results**
   - Analyze vulnerability findings
   - Prioritize critical issues
   - Plan remediation activities

## Sample Scan Policy
```json
{
  "name": "Basic Network Scan",
  "description": "Standard vulnerability assessment",
  "settings": {
    "port_scanning": "common",
    "service_detection": true,
    "safe_checks": true,
    "max_hosts": 50,
    "max_checks": 5
  }
}
```

## Sample Output
```
Scan Results Summary:
Target: 192.168.1.10 (Web Server)
- Critical: 2 (Unpatched Apache, SSL vulnerabilities)
- High: 5 (Missing security headers, weak ciphers)
- Medium: 12 (Information disclosure, outdated software)
- Low: 8 (Banner grabbing, directory listings)

Target: 192.168.1.20 (Database Server)
- Critical: 1 (Default credentials)
- High: 3 (Unencrypted connections)
- Medium: 7 (Configuration issues)
- Low: 4 (Version disclosure)
```

## Best Practices
- Start with safe checks enabled
- Scan during low-traffic periods
- Focus on critical and high severity issues first
- Document baseline security posture
- Schedule regular basic scans
