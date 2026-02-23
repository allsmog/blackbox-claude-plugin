---
name: session-init
description: |
  Initialize HTB pentesting session, load previous findings, and set up workspace.
  Runs automatically at the start of each session.
event: SessionStart
---

# Session Initialization Hook

## Purpose
Automatically initializes the pentesting environment and restores previous session state when starting a new Claude Code session.

## Behavior

### On Session Start
1. Check for existing state file: `.claude/blackbox-htb.local.md`
2. If state exists, load and display previous progress
3. Verify output directories exist
4. Remind user of current phase and next steps

### State File Structure
The state file `.claude/blackbox-htb.local.md` stores:

```yaml
---
target: 10.10.10.5
domain: domain.local
started: 2024-01-15T10:30:00
current_phase: enumeration
---

# HTB Session: <TARGET>

## Progress
- [x] Environment setup verified
- [x] Initial reconnaissance complete
- [x] Full port scan complete
- [ ] Service enumeration in progress
- [ ] Exploitation
- [ ] Privilege escalation

## Open Ports
- 22/tcp (ssh) - OpenSSH 8.2
- 80/tcp (http) - Apache 2.4.41
- 445/tcp (smb) - Samba 4.x

## Credentials Found
| Username | Password | Source |
|----------|----------|--------|
| admin | Summer2024! | LDAP description |

## Users Discovered
- administrator
- john.smith
- svc_backup

## Current Notes
- Web app at port 80 has directory listing
- SMB allows null session
- Potential path traversal in /files endpoint

## Next Steps
1. Enumerate SMB shares with null session
2. Test path traversal on web app
3. Try found credentials on SSH
```

### Session Resume Message
When state is found, display:

```markdown
## 🔄 Resuming HTB Session

**Target**: 10.10.10.5
**Current Phase**: Service Enumeration

### Progress Summary
- Reconnaissance: ✓ Complete
- Ports found: 22, 80, 445
- Credentials: 1 found

### Recommended Next Action
Continue with SMB enumeration or run `/bb-enum` for full service enumeration.

Type `/blackbox status` to see full session details.
```

### No Previous Session
When no state exists, display:

```markdown
## Ready for New HTB Session

No previous session found. Start a new pentest with:

```
/blackbox <target-ip>
```

Or verify your environment with:

```
/bb-setup
```
```

### Command Cheatsheet
Always display this cheatsheet on session start:

```markdown
## Plugin Command Cheatsheet

| Phase | Command | Purpose |
|-------|---------|---------|
| Setup | `/bb-setup` | Verify tools and environment |
| Setup | `/blackbox <IP>` | Initialize new target |
| Recon | `/bb-recon` | Port scanning and service detection |
| Enum | `/bb-enum` | Service enumeration (SMB, LDAP, etc.) |
| Enum | `/bb-web` | Web enumeration + vhost fuzzing |
| Enum | `/bb-ad` | Active Directory attacks |
| Attack | `/bb-crack <hash>` | Hash cracking |
| Attack | `/bb-shell` | Shell management and payloads |
| Privesc | `/bb-privesc` | Privilege escalation checks |
| Privesc | `/bb-container` | Container escape analysis |
| Util | `/bb-spray` | Credential spraying |

**Agents** (triggered automatically or manually):
- `exploit-suggester` - CVE lookup and exploitation guidance
- `credential-hunter` - Systematic credential discovery
- `container-analyzer` - Docker/LXC escape vectors

**Pro Tip**: The plugin will suggest these commands when you describe tasks manually (e.g., "run nmap" triggers a suggestion to use `/bb-recon`).
```

## Directory Setup
Ensure these directories exist:
```bash
mkdir -p recon enum exploit privesc
```

## Integration
This hook works with all other commands to maintain persistent state across sessions.
