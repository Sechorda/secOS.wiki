# secOS Wiki

## Installation
Download from [https://sec-os.com](https://sec-os.com)

## Core Stack
- **Window Manager**: AwesomeWM with custom theme and configuration
- **Compositor**: Picom
- **Terminal**: Kitty
- **Browser**: Firefox with security-focused extensions
  - DOMLogger++
  - PwnFox
  - Wappalyzer

## CLI Tools

### Recon
Reconnaissance automation framework that integrates multiple tools for target enumeration.

```
recon.py <domain> [-full] [-aws]

Arguments:
  domain        Target domain to scan
  -full         Run full scan including Amass
  -aws          Use Fireprox for scanning (requires configured AWS credentials)
```

The -aws flag utilizes Fireprox to create an HTTP API Gateway that acts as a proxy tunnel, providing pseudo-infinite IP addresses for scanning. Requires aws-configure with valid AWS identity/profile.

JSluice is used during scanning to parse JavaScript files for secrets and potentially insecure implementations.

Results are organized in the Obsidian vault under domain-specific folders:
- overview.md: Main findings including
  - WAF detections
  - Subdomain takeover opportunities
  - CORS misconfigurations
  - TXT records
  - Complete subdomain table with IP/HTTP status
- Arjun/: API endpoint parameter discovery
- CloudBrute/: Cloud infrastructure findings
- FFUF/: Content discovery results
- Gospider/: Crawled endpoints and JavaScript files
- JSluice/: Extracted secrets and endpoints from JS files

### Infra
Interactive AWS infrastructure management tool launched via:

```
infra.py
```

Provides a menu-driven interface for:
- EC2 instance management (list, start, stop)
- Route53 DNS configuration
- Security group setup
- AMI selection (Debian 12 or custom)

Requires aws-configure with valid AWS identity/profile for all operations.
