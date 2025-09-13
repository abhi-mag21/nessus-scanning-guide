# Host Discovery

## Overview
Host Discovery identifies live hosts on the network using various techniques like ping sweeps and port probes to determine which IP addresses are active and responding.

## Use Cases
- Network mapping and topology discovery
- Identify active systems before vulnerability scanning
- Asset inventory management
- Network troubleshooting

## Example Configuration

### Target Setup
```
Target: 192.168.1.0/24
Method: ICMP + TCP + UDP discovery
Ports: Top 100 common ports
```

### Discovery Techniques
- **ICMP Echo**: Standard ping requests
- **TCP SYN**: SYN packets to common ports
- **UDP**: UDP packets to common services
- **ARP**: ARP requests for local subnet

## Steps to Follow

1. **Define Network Range**
   - Specify IP ranges or subnets
   - Consider network segmentation
   - Plan for large networks

2. **Configure Discovery**
   - Create new "Host Discovery" scan
   - Set target IP ranges
   - Select discovery methods
   - Configure timing options

3. **Execute Discovery**
   - Launch the scan
   - Monitor network impact
   - Review progress

4. **Analyze Results**
   - Review discovered hosts
   - Verify active systems
   - Update asset inventory

## Sample Command (CLI equivalent)
```bash
# Nmap equivalent for reference
nmap -sn 192.168.1.0/24
nmap -PS22,80,443 192.168.1.0/24
```

## Sample Output
```
Host Discovery Results:
✓ 192.168.1.1 - Gateway (ICMP response)
✓ 192.168.1.10 - Web Server (TCP 80/443)
✓ 192.168.1.20 - Mail Server (TCP 25/587)
✓ 192.168.1.30 - Database (TCP 3306)
✗ 192.168.1.40 - No response
✓ 192.168.1.50 - Workstation (ICMP response)

Total: 4 active hosts discovered
```

## Best Practices
- Use multiple discovery methods
- Consider firewall rules that may block probes
- Start with less intrusive methods (ICMP)
- Document discovered hosts immediately
- Schedule regular discovery scans
