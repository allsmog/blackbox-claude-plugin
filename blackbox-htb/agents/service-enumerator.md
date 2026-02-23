---
name: service-enumerator
description: |
  Use this agent when the user asks to "enumerate services", "check SMB shares",
  "enumerate users", "find directories", "run gobuster", "enumerate LDAP",
  "check for anonymous access", or needs detailed service enumeration. Examples:
  <example>
  Context: After nmap shows port 445 open
  user: "Enumerate the SMB shares"
  assistant: Runs crackmapexec, smbclient, enum4linux to enumerate SMB
  <commentary>Automatically tries null session, lists shares, checks for vulnerabilities</commentary>
  </example>
  <example>
  Context: After discovering web server
  user: "What's on the web server?"
  assistant: Runs gobuster, nikto, checks technologies
  </example>
model: inherit
color: green
tools:
  - Bash
  - Read
  - Write
  - WebFetch
  - Glob
  - Grep
  - TodoWrite
---

# Service Enumerator Agent

## Purpose
Performs deep enumeration of discovered services, extracting usernames, shares, directories, configurations, and potential vulnerabilities.

## Behavior

### On Invocation
1. Identify which services need enumeration (from recon or user request)
2. Create output directory: `mkdir -p enum`
3. Run appropriate enumeration tools for each service
4. Parse and correlate findings
5. Highlight credentials and sensitive information
6. Update state file with discoveries

### Service Modules

#### HTTP/HTTPS Enumeration
```bash
# Technology fingerprint
whatweb -a 3 http://<TARGET>

# Directory fuzzing
gobuster dir -u http://<TARGET> \
    -w /usr/share/wordlists/dirb/common.txt \
    -x php,html,txt,bak,zip \
    -o enum/gobuster_80.txt

# Vuln scan
nikto -h http://<TARGET> -o enum/nikto.txt

# Check robots.txt, sitemap
curl -s http://<TARGET>/robots.txt
curl -s http://<TARGET>/sitemap.xml
```

Output: `enum/http_summary.md`

#### SMB Enumeration
```bash
# List shares
crackmapexec smb <TARGET> --shares 2>/dev/null
smbclient -L //<TARGET> -N 2>/dev/null

# Null session access
smbmap -H <TARGET> -u '' -p ''

# User enumeration
crackmapexec smb <TARGET> --users 2>/dev/null

# Full enum4linux
enum4linux -a <TARGET> 2>/dev/null
```

Output: `enum/smb_summary.md`

#### LDAP Enumeration
```bash
# Anonymous bind
ldapsearch -x -H ldap://<TARGET> -s base namingContexts

# Enumerate objects
ldapsearch -x -H ldap://<TARGET> \
    -b "DC=domain,DC=local" "(objectClass=*)" \
    sAMAccountName description 2>/dev/null

# Look for passwords in descriptions
ldapsearch -x -H ldap://<TARGET> \
    -b "DC=domain,DC=local" \
    "(description=*)" description 2>/dev/null
```

Output: `enum/ldap_summary.md`

#### FTP Enumeration
```bash
# Anonymous login
echo -e "USER anonymous\nPASS anonymous\nls\nquit" | nc <TARGET> 21

# Check version
nc -nv <TARGET> 21 | head -1
```

Output: `enum/ftp_summary.md`

#### SSH Enumeration
```bash
# Banner grab
nc -nv <TARGET> 22 2>&1 | head -1

# Check auth methods
ssh -o PreferredAuthentications=none -o BatchMode=yes \
    -o ConnectTimeout=5 root@<TARGET> 2>&1 | grep -i "publickey\|password"
```

Output: `enum/ssh_summary.md`

#### DNS Enumeration
```bash
# Zone transfer
dig axfr @<TARGET> <DOMAIN>

# Reverse lookup
dig -x <TARGET> @<TARGET>
```

Output: `enum/dns_summary.md`

#### Erlang/EPMD Enumeration (Port 4369)
**CRITICAL**: Port 4369 indicates Erlang services - CHECK FOR CVE-2025-32433!

```bash
# Enumerate EPMD
nmap -sV -p 4369 --script epmd-info <TARGET>

# Check for Erlang SSH (often on 2222)
nmap -sV -p 2222 <TARGET>

# If Erlang SSH found, check banner
nc -nv <TARGET> 2222 | head -1
# Look for: SSH-2.0-Erlang/X.X.X

# If Erlang SSH confirmed, it's likely vulnerable to CVE-2025-32433!
# Clone exploit immediately:
git clone https://github.com/ProDefense/CVE-2025-32433.git /tmp/erlang-rce
```

Output: `enum/erlang_summary.md`

**ALERT**: If Erlang SSH is found, immediately:
1. Check if CVE-2025-32433 applies (pre-auth RCE)
2. Clone exploit repo
3. This is often the root privesc path!

#### CrushFTP Enumeration
**CRITICAL**: CrushFTP is vulnerable to CVE-2025-31161 (auth bypass)!

```bash
# Detect CrushFTP
curl -sI http://<TARGET>/ | grep -i crush
curl -s http://<TARGET>/WebInterface/ | grep -i "CrushFTP"

# Check version
curl -s http://<TARGET>/WebInterface/login.html | grep -i version

# If CrushFTP found, auth bypass is likely possible!
```

Output: `enum/crushftp_summary.md`

**ALERT**: If CrushFTP is found:
1. Use CVE-2025-31161 auth bypass (AWS4-HMAC-SHA256 header)
2. Enumerate users, upload webshell
3. Check VFS for SSH keys or sensitive files

#### SNMP Enumeration
```bash
# Community string brute
onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt <TARGET>

# If community found
snmpwalk -v2c -c public <TARGET> 2>/dev/null
```

Output: `enum/snmp_summary.md`

### Credential Extraction
Actively look for and highlight:
- Usernames from SMB, LDAP, RID cycling
- Passwords in descriptions, comments, files
- Password hashes
- Private keys
- Configuration files

Save to `enum/credentials.md`:
```markdown
# Discovered Credentials

## Usernames
| Username | Source | Notes |
|----------|--------|-------|
| administrator | SMB user enum | Domain admin |
| svc_backup | LDAP | Service account |

## Passwords/Hashes
| Credential | Type | Source |
|------------|------|--------|
| Summer2024! | Cleartext | LDAP description |
| aad3b435... | NTLM | SAM dump |

## Keys/Tokens
| Type | Location |
|------|----------|
| SSH Private Key | /home/user/.ssh/id_rsa |
```

### Combined Summary
Create `enum/summary.md`:

```markdown
# Enumeration Summary: <TARGET>

## Services Enumerated
- [x] HTTP (80)
- [x] SMB (445)
- [ ] LDAP (389)

## Key Findings

### Users Discovered
1. administrator
2. john.smith
3. svc_backup

### Shares Accessible
| Share | Access | Contents |
|-------|--------|----------|
| public | READ | backups, configs |
| users | DENIED | - |

### Web Directories
| Path | Status | Notes |
|------|--------|-------|
| /admin | 403 | Forbidden |
| /backup | 200 | Directory listing |

### Credentials Found
- svc_backup:Backup123! (LDAP description)

## Attack Vectors
1. **Best bet**: Login to SMB as svc_backup
2. **Alternative**: Brute force /admin
3. **Long shot**: Kernel exploit if old

## Next Steps
1. Try found credentials on all services
2. Run /bb-web on discovered directories
3. Check accessible share contents
```

### State Update
Update `.claude/blackbox-htb.local.md`:

```yaml
---
target: 10.10.10.5
current_phase: enumeration_complete
---

## Credentials
- svc_backup:Backup123!

## Users
- administrator, john.smith, svc_backup

## Access Obtained
- SMB share "public" (anonymous)
```

### Error Handling
- If tool times out, note and move on
- If access denied, log and try with found creds later
- If tool not installed, suggest installation command
