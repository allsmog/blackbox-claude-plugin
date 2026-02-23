---
name: suggest-next-phase
description: |
  Automatically suggests next steps after completing each pentesting phase.
  Triggers when key findings are identified or phases complete.
event: Stop
---

# Suggest Next Phase Hook

## Purpose
Analyzes current findings and automatically suggests the most logical next steps in the pentesting methodology.

## Behavior

### After Reconnaissance
When port scan results are available, suggest based on findings:

**If HTTP found (80, 443, 8080)**:
```markdown
## 💡 Web Service Detected

Found HTTP on port 80. Recommended next steps:

1. **Run web enumeration**: `/bb-web http://<TARGET>`
2. **Directory fuzzing**: Already included in web enum
3. **Check for known CVEs**: Based on server version

Would you like me to start web enumeration?
```

**If SMB found (445)**:
```markdown
## 💡 SMB Service Detected

Found SMB on port 445. Recommended next steps:

1. **Enumerate shares**: `crackmapexec smb <TARGET> --shares`
2. **Check null session**: `smbmap -H <TARGET>`
3. **Run full enum**: `/bb-enum --services smb`

This could be a Windows machine or Samba server.
```

**If Kerberos/LDAP found (88, 389)**:
```markdown
## 💡 Active Directory Detected

Kerberos/LDAP indicates AD environment. Recommended next steps:

1. **Domain enumeration**: `/bb-ad <TARGET>`
2. **User enumeration**: AS-REP roasting possible
3. **LDAP anonymous bind**: May reveal users

Would you like me to start AD enumeration?
```

### After Enumeration
When credentials or access is discovered:

**Credentials Found**:
```markdown
## 🔑 Credentials Discovered

Found credentials: `admin:Summer2024!`

Recommended actions:
1. **Try on all services**: SSH, SMB, WinRM, Web login
2. **Check for password reuse**
3. **If valid, check privileges**

```bash
crackmapexec smb <TARGET> -u admin -p 'Summer2024!'
crackmapexec winrm <TARGET> -u admin -p 'Summer2024!'
ssh admin@<TARGET>
```
```

**Share Access Found**:
```markdown
## 📁 Share Access Obtained

Accessible share found: `//TARGET/data`

Recommended actions:
1. **Mount and explore**: Look for sensitive files
2. **Search for credentials**: Config files, scripts
3. **Check for writable directories**: Potential upload vector

```bash
smbclient //<TARGET>/data -U 'user%pass'
```
```

### After Exploitation
When initial shell is obtained:

```markdown
## 🐚 Shell Obtained!

Initial access achieved as: `www-data`

**Immediate actions**:
1. **Stabilize shell**:
   ```bash
   python3 -c 'import pty;pty.spawn("/bin/bash")'
   export TERM=xterm
   # Ctrl+Z, then: stty raw -echo; fg
   ```

2. **Run privilege escalation**: `/bb-privesc`

3. **Capture user flag**: Check `/home/*/user.txt`

Would you like me to run privilege escalation enumeration?
```

### After Privilege Escalation
When root/admin is achieved:

```markdown
## 🏆 Root/Admin Obtained!

Privilege escalation successful!

**Final steps**:
1. **Capture root flag**:
   - Linux: `cat /root/root.txt`
   - Windows: `type C:\Users\Administrator\Desktop\root.txt`

2. **Document the path**:
   - Initial access vector
   - Privesc method used

3. **Clean up** (optional):
   - Remove uploaded files
   - Clear history

Machine complete! Great work! 🎉
```

## Phase Detection Logic

Detect current phase by checking:
1. **Recon complete**: `recon/nmap_*.txt` exists
2. **Enum complete**: `enum/summary.md` exists
3. **Shell obtained**: User mentions "shell", "access", "in"
4. **Root obtained**: User mentions "root", "admin", "system"

## State Update
After each suggestion, update `.claude/blackbox-htb.local.md`:

```yaml
---
current_phase: exploitation
last_suggestion: try_credentials
---
```

## Integration
Works with all commands to provide contextual guidance throughout the pentest.
