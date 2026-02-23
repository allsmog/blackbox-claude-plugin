---
name: bb-setup
description: |
  Verify penetration testing environment and tool installation.
  Use this before starting an HTB machine to ensure all required tools are available.
argument-hint: "[--install-missing] [--check-vpn]"
allowed-tools:
  - Bash
  - Write
  - Read
---

# Environment Setup Verification

## Overview
Verifies that all required penetration testing tools are installed and accessible. Optionally installs missing tools.

## Tool Categories

### Core Tools (Required)
```bash
# Network scanning
which nmap masscan

# Web enumeration
which gobuster feroxbuster nikto whatweb

# Credential attacks
which hydra medusa

# Windows/AD tools
which crackmapexec impacket-smbclient smbclient

# Utilities
which curl wget nc netcat
```

### Optional Tools (Recommended)
```bash
# Exploit search
which searchsploit

# Directory fuzzing alternatives
which ffuf wfuzz

# Password cracking
which john hashcat

# Reverse shell helpers
which rlwrap
```

### Privilege Escalation Scripts
Check for linpeas/winpeas availability:
```bash
# Check local copies
ls -la ~/tools/linpeas.sh ~/tools/winpeas.exe 2>/dev/null

# Or download locations
ls -la /opt/privilege-escalation-awesome-scripts-suite/ 2>/dev/null
```

## Installation Commands

### Kali/Parrot (apt-based)
```bash
sudo apt update
sudo apt install -y nmap gobuster nikto hydra crackmapexec smbclient \
    curl wget netcat-openbsd rlwrap feroxbuster exploitdb
```

### macOS (brew-based)
```bash
brew install nmap gobuster nikto hydra curl wget netcat
pip3 install crackmapexec
```

### Python Tools
```bash
pip3 install impacket crackmapexec
```

### Linpeas/Winpeas Download
```bash
mkdir -p ~/tools
# Linpeas
curl -L https://github.com/carlospolop/PEASS-ng/releases/latest/download/linpeas.sh -o ~/tools/linpeas.sh
chmod +x ~/tools/linpeas.sh

# Winpeas
curl -L https://github.com/carlospolop/PEASS-ng/releases/latest/download/winPEASany.exe -o ~/tools/winpeas.exe
```

## VPN Verification
```bash
# Check if connected to HTB VPN
ip addr show tun0 2>/dev/null || echo "No VPN connection detected"

# Verify HTB network reachability
ping -c 1 10.10.10.1 2>/dev/null && echo "HTB network reachable"
```

## Wordlist Verification
```bash
# Check common wordlist locations
ls /usr/share/wordlists/rockyou.txt 2>/dev/null
ls /usr/share/wordlists/dirb/common.txt 2>/dev/null
ls /usr/share/seclists/ 2>/dev/null
```

### Download SecLists if Missing
```bash
sudo git clone https://github.com/danielmiessler/SecLists.git /usr/share/seclists
```

## Output
Generate a setup report:

```markdown
# Environment Check Results

## Core Tools
| Tool | Status | Version |
|------|--------|---------|
| nmap | ✓ | 7.94 |
| gobuster | ✓ | 3.6 |
...

## Missing Tools
- [List any missing tools with install commands]

## VPN Status
- Connected: Yes/No
- Interface: tun0
- IP: 10.10.x.x

## Ready to Start: YES/NO
```

## Error Handling
- If tools missing and --install-missing not set, provide install commands
- If VPN not connected, remind user to connect before scanning
- If running as non-root, warn about limitations (SYN scans, etc.)
