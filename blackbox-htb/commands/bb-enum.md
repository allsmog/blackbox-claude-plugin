---
name: bb-enum
description: |
  Service-specific enumeration based on discovered ports.
  Automatically selects appropriate enumeration techniques for each service.
  Use after /bb-recon to deeply enumerate discovered services.
argument-hint: "<target-ip> [--services <svc1,svc2>] [--all]"
allowed-tools:
  - Bash
  - Read
  - Write
  - Glob
  - Grep
  - TodoWrite
---

# Service Enumeration

## Overview
Performs targeted enumeration for each discovered service. Automatically selects appropriate tools and techniques based on the service type.

## Service Enumeration Modules

### HTTP/HTTPS (80, 443, 8080, 8443)
```bash
# Technology identification
whatweb http://<TARGET>

# Directory fuzzing
gobuster dir -u http://<TARGET> -w /usr/share/wordlists/dirb/common.txt -o enum/gobuster.txt -x php,html,txt,bak

# Alternative with feroxbuster (recursive)
feroxbuster -u http://<TARGET> -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -o enum/ferox.txt

# Vulnerability scanning
nikto -h http://<TARGET> -o enum/nikto.txt

# Virtual host enumeration
gobuster vhost -u http://<TARGET> -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Check for common files
curl -s http://<TARGET>/robots.txt
curl -s http://<TARGET>/sitemap.xml
curl -s http://<TARGET>/.git/HEAD
```

### SMB (139, 445)
```bash
# Share enumeration
crackmapexec smb <TARGET> --shares
smbclient -L //<TARGET> -N

# Null session
smbmap -H <TARGET>
smbmap -H <TARGET> -u '' -p ''

# User enumeration
crackmapexec smb <TARGET> --users
enum4linux -a <TARGET>

# Known vulnerabilities
nmap --script smb-vuln* -p445 <TARGET>
```

### LDAP (389, 636)
```bash
# Anonymous bind
ldapsearch -x -H ldap://<TARGET> -b "DC=domain,DC=local"

# Enumerate users
ldapsearch -x -H ldap://<TARGET> -b "DC=domain,DC=local" "(objectClass=user)"

# With credentials
ldapsearch -x -H ldap://<TARGET> -D "user@domain.local" -w 'password' -b "DC=domain,DC=local"
```

### Kerberos (88)
```bash
# User enumeration
kerbrute userenum -d <DOMAIN> --dc <TARGET> /usr/share/seclists/Usernames/xato-net-10-million-usernames.txt

# AS-REP Roasting
GetNPUsers.py <DOMAIN>/ -no-pass -usersfile users.txt -dc-ip <TARGET>
```

### FTP (21)
```bash
# Anonymous login
ftp <TARGET>
# Try: anonymous / anonymous

# Banner grab
nc -nv <TARGET> 21

# NSE scripts
nmap --script ftp-anon,ftp-bounce,ftp-vuln* -p21 <TARGET>
```

### SSH (22)
```bash
# Banner grab
nc -nv <TARGET> 22

# Auth methods
ssh -o PreferredAuthentications=none -o BatchMode=yes <TARGET> 2>&1 | grep -i "publickey\|password"

# User enumeration (if vulnerable)
# Check for OpenSSH < 7.7 user enum
```

### DNS (53)
```bash
# Zone transfer
dig axfr @<TARGET> <DOMAIN>
dnsrecon -d <DOMAIN> -n <TARGET> -t axfr

# Subdomain enumeration
dnsrecon -d <DOMAIN> -n <TARGET> -t brt -D /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

### SMTP (25)
```bash
# User enumeration
smtp-user-enum -M VRFY -U /usr/share/seclists/Usernames/Names/names.txt -t <TARGET>

# Check for open relay
nmap --script smtp-open-relay -p25 <TARGET>
```

### SNMP (161 UDP)
```bash
# Community string brute
onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt <TARGET>

# Enumerate with found string
snmpwalk -v2c -c public <TARGET>
```

### MySQL (3306)
```bash
# Default credentials
mysql -h <TARGET> -u root -p

# NSE scripts
nmap --script mysql-* -p3306 <TARGET>
```

### MSSQL (1433)
```bash
# Enumerate
crackmapexec mssql <TARGET>

# Default credentials
impacket-mssqlclient <USER>:<PASS>@<TARGET>

# Enable xp_cmdshell
EXEC sp_configure 'xp_cmdshell', 1; RECONFIGURE;
```

### Redis (6379)
```bash
# Check unauthenticated access
redis-cli -h <TARGET> INFO

# Get all keys
redis-cli -h <TARGET> KEYS *
```

### WinRM (5985, 5986)
```bash
# Check access with credentials
crackmapexec winrm <TARGET> -u <USER> -p <PASS>

# Get shell
evil-winrm -i <TARGET> -u <USER> -p <PASS>
```

## Output Format

```markdown
# Enumeration Results: <TARGET>

## HTTP/HTTPS
### Technologies
- [CMS, framework, server]

### Directories Found
| Path | Status | Size | Notes |
|------|--------|------|-------|

### Interesting Files
- [robots.txt, backups, configs]

## SMB
### Shares
| Share | Access | Notes |
|-------|--------|-------|

### Users Found
- [usernames]

## [Other Services]
...

## Credentials Discovered
| Source | Username | Password | Service |
|--------|----------|----------|---------|

## Next Steps
1. [Prioritized attack vectors]
```

## Error Handling
- If tool not installed, suggest installation
- If access denied, note and move on
- If timeout, increase wait time or try different approach
