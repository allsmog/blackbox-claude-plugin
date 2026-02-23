---
name: bb-recon
description: |
  Automated network reconnaissance against a target.
  Runs comprehensive port scanning with nmap, identifies services, and discovers attack surface.
  Use this as the first step when attacking an HTB machine.
argument-hint: "<target-ip> [--quick] [--full] [--udp]"
allowed-tools:
  - Bash
  - Write
  - Read
  - TodoWrite
---

# Network Reconnaissance

## Overview
Performs comprehensive network reconnaissance to discover open ports, running services, and potential attack vectors.

## Scan Strategy

### Quick Scan (Default)
Fast discovery of common ports with service detection:
```bash
nmap -sC -sV -oA recon/nmap_quick <TARGET>
```

### Full TCP Scan
Complete port coverage (takes longer):
```bash
nmap -p- -T4 --min-rate=1000 -oA recon/nmap_full <TARGET>
```

### Targeted Scan
After discovering open ports, run detailed scan:
```bash
nmap -sC -sV -p<PORTS> -oA recon/nmap_targeted <TARGET>
```

### UDP Scan
Check for UDP services (requires root):
```bash
sudo nmap -sU --top-ports 50 -oA recon/nmap_udp <TARGET>
```

## Execution Flow

### Step 1: Create Output Directory
```bash
mkdir -p recon
```

### Step 2: Run Quick Scan
```bash
nmap -sC -sV -oA recon/nmap_quick <TARGET>
```

Parse output and identify:
- Open ports
- Service versions
- Script output (default NSE scripts)
- OS detection hints

### Step 3: Run Full Port Scan (Background)
```bash
nmap -p- -T4 --min-rate=1000 -oA recon/nmap_full <TARGET> &
```

### Step 4: Analyze Results
For each discovered service, note:
- Port number
- Service name
- Version information
- Any banners or additional info

## Common Port Analysis

| Port | Service | Next Steps |
|------|---------|------------|
| 21 | FTP | Check anonymous login, version exploits |
| 22 | SSH | Banner grab, check version, brute force |
| 23 | Telnet | Check for auth bypass, credentials |
| 25 | SMTP | User enumeration, relay testing |
| 53 | DNS | Zone transfer, subdomain enum |
| 80/443 | HTTP/S | Web enumeration, nikto, gobuster |
| 110/143 | POP3/IMAP | Mail enumeration |
| 139/445 | SMB | Share enum, null session, vuln scan |
| 389/636 | LDAP | AD enumeration, anonymous bind |
| 1433 | MSSQL | Default creds, xp_cmdshell |
| 3306 | MySQL | Default creds, UDF |
| 3389 | RDP | BlueKeep, brute force |
| 5432 | PostgreSQL | Default creds |
| 5985/5986 | WinRM | Evil-WinRM access |
| 6379 | Redis | Unauth access, RCE |
| 8080 | HTTP-Alt | Web enumeration |
| 27017 | MongoDB | Unauth access |

## Output Format
Create structured findings:

```markdown
# Reconnaissance Results: <TARGET>

## Scan Summary
- Quick scan completed: [timestamp]
- Full scan completed: [timestamp]
- UDP scan completed: [timestamp]

## Open Ports

### TCP
| Port | State | Service | Version |
|------|-------|---------|---------|

### UDP
| Port | State | Service | Version |
|------|-------|---------|---------|

## Interesting Findings
- [Notable script outputs]
- [Version-specific vulnerabilities]
- [Misconfigurations]

## Recommended Next Steps
1. [Based on findings]
2. [Prioritized by likelihood]
```

## Nmap Script Categories
For deeper analysis:
```bash
# Vulnerability scripts
nmap --script vuln -p<PORTS> <TARGET>

# Safe discovery scripts
nmap --script safe -p<PORTS> <TARGET>

# SMB-specific
nmap --script smb-enum* -p445 <TARGET>

# HTTP-specific
nmap --script http-enum -p80,443 <TARGET>
```

## Error Handling
- If scan seems to hang, target may have IDS/IPS - try slower scan
- If root required for SYN scan, use -sT for connect scan
- If host seems down, try -Pn to skip host discovery
