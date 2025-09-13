# Reporting

## Overview
Nessus reporting generates detailed vulnerability reports with risk ratings, executive summaries, technical details, and customizable templates for different audiences.

## Use Cases
- Executive security briefings
- Technical remediation guidance
- Compliance documentation
- Trend analysis and metrics
- Audit trail maintenance

## Report Types

### Executive Summary
- High-level risk overview
- Business impact assessment
- Strategic recommendations
- Compliance status

### Technical Report
- Detailed vulnerability findings
- Remediation steps
- CVSS scores and ratings
- Proof of concept details

### Compliance Report
- Regulatory requirement mapping
- Control effectiveness
- Gap analysis
- Remediation timeline

## Steps to Follow

1. **Select Report Template**
   - Choose appropriate template
   - Customize for audience
   - Configure data filters

2. **Configure Report Settings**
   - Select scan results
   - Apply filters and grouping
   - Set output format

3. **Generate Report**
   - Execute report generation
   - Review output quality
   - Validate data accuracy

4. **Distribute and Track**
   - Share with stakeholders
   - Track remediation progress
   - Schedule follow-up reports

## Sample Report Configuration
```json
{
  "report_config": {
    "name": "Monthly Security Assessment",
    "template": "executive_summary",
    "filters": {
      "severity": ["Critical", "High"],
      "date_range": "last_30_days",
      "hosts": "production_servers"
    },
    "format": "PDF",
    "sections": [
      "executive_summary",
      "vulnerability_summary",
      "remediation_timeline",
      "compliance_status"
    ]
  }
}
```

## Report Examples

### Executive Dashboard
```
Security Posture Summary
========================
Overall Risk Level: HIGH
Critical Vulnerabilities: 12
High Risk Systems: 8
Compliance Score: 78%

Top Risks:
1. Unpatched web servers (5 systems)
2. Default credentials (3 systems)  
3. SSL/TLS vulnerabilities (7 systems)

Recommended Actions:
- Immediate patching required
- Credential policy enforcement
- SSL certificate updates
```

### Technical Findings
```
Vulnerability Details
====================
Plugin ID: 45590
Title: Apache HTTP Server Multiple Vulnerabilities
CVSS Score: 9.8 (Critical)
Affected Hosts: 192.168.1.10, 192.168.1.15

Description:
The remote Apache HTTP server is affected by multiple 
vulnerabilities that could allow remote code execution.

Solution:
Upgrade Apache to version 2.4.54 or later.
Apply security patches immediately.

References:
- CVE-2022-31813
- CVE-2022-30522
```

## Custom Report Templates

### Python Report Generator
```python
import json
from datetime import datetime

class NessusReportGenerator:
    def __init__(self, scan_data):
        self.scan_data = scan_data
        
    def generate_executive_summary(self):
        critical = len([v for v in self.scan_data if v['severity'] == 'Critical'])
        high = len([v for v in self.scan_data if v['severity'] == 'High'])
        
        summary = f"""
        Executive Security Summary
        Date: {datetime.now().strftime('%Y-%m-%d')}
        
        Critical Issues: {critical}
        High Priority: {high}
        
        Immediate Action Required: {critical > 0}
        """
        return summary
        
    def generate_remediation_plan(self):
        # Group vulnerabilities by solution
        remediation_groups = {}
        for vuln in self.scan_data:
            solution = vuln.get('solution', 'Manual review required')
            if solution not in remediation_groups:
                remediation_groups[solution] = []
            remediation_groups[solution].append(vuln)
        
        return remediation_groups
```

## Best Practices
- Tailor reports to audience needs
- Include actionable recommendations
- Use consistent formatting and branding
- Automate regular report generation
- Track remediation progress over time
- Maintain historical reporting data
- Include compliance mapping when relevant
- Provide clear next steps and timelines
