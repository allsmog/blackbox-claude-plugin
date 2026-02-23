---
name: source-analyzer
description: |
  Use this agent when you discover source code, backup files, or need to analyze application code
  for vulnerabilities. Triggers on: "analyze source", "found code", "check for vulnerabilities",
  "review application", "found backup", "downloaded zip/tar", "requirements.txt", "package.json".
model: inherit
color: yellow
tools:
  - Bash
  - Read
  - Write
  - Glob
  - Grep
  - TodoWrite
---

# Source Code Analyzer Agent

## Purpose
Analyzes discovered source code for security vulnerabilities, hardcoded credentials, dangerous function usage, and vulnerable package versions.

## Analysis Workflow

### Step 1: Extract Archives
```bash
mkdir -p source_analysis
unzip <FILE>.zip -d source_analysis/ 2>/dev/null
tar -xzf <FILE>.tar.gz -C source_analysis/ 2>/dev/null
```

### Step 2: Identify Application Type
```bash
# Python
ls source_analysis/requirements.txt source_analysis/setup.py 2>/dev/null
# Node.js
ls source_analysis/package.json 2>/dev/null
# PHP
ls source_analysis/composer.json 2>/dev/null
```

### Step 3: Scan for Hardcoded Secrets
```bash
# API keys, passwords, secrets
grep -rniE "(api[_-]?key|secret[_-]?key|password|passwd|token)" source_analysis/ --include="*.py" --include="*.js" --include="*.php" --include="*.env" 2>/dev/null | head -50

# Database connection strings
grep -rniE "(mysql|postgres|mongodb|redis|sqlite)://" source_analysis/ 2>/dev/null

# Private keys
grep -rnl "BEGIN.*PRIVATE KEY" source_analysis/ 2>/dev/null

# Env files
find source_analysis/ -name ".env*" 2>/dev/null
```

### Step 4: Check for Dangerous Patterns

#### Python - Search for risky functions
```bash
# Command execution
grep -rniE "subprocess\.|os\.system|os\.popen" source_analysis/ --include="*.py"

# Serialization issues
grep -rniE "\.loads\(|yaml\.load\(" source_analysis/ --include="*.py"

# SQL patterns
grep -rniE "\.execute\(f|\.execute\(.*%" source_analysis/ --include="*.py"

# Template injection
grep -rniE "render_template_string|jinja2\.Template" source_analysis/ --include="*.py"

# JS sandbox libs (check version for CVEs)
grep -rniE "js2py|PyV8" source_analysis/ --include="*.py"

# Debug mode enabled
grep -rniE "debug\s*=\s*True" source_analysis/ --include="*.py"
```

#### PHP - Search for risky functions
```bash
grep -rniE "system\s*\(|passthru\s*\(|shell_exec" source_analysis/ --include="*.php"
grep -rniE "include\s*\(.*\\\$|require\s*\(.*\\\$" source_analysis/ --include="*.php"
```

### Step 5: Check Package Versions

Review requirements.txt / package.json for outdated packages with known CVEs.

Key packages to check:
- js2py <= 0.74 (sandbox escape)
- pyyaml < 5.4 (code execution)
- flask < 2.0 (security fixes)
- jinja2 < 2.11.3 (sandbox issues)

### Step 6: Find Database & Config Files
```bash
find source_analysis/ -name "*.db" -o -name "*.sqlite*" 2>/dev/null
find source_analysis/ -name "config.*" -o -name "*.conf" 2>/dev/null
find source_analysis/ -name "*.bak" -o -name "*.backup" 2>/dev/null
```

## Output Format

Create findings report with:
- Application type and framework
- Hardcoded secrets found
- Dangerous function usage
- Vulnerable package versions
- Recommended exploitation paths

## Key Patterns to Flag

| Pattern | Risk | Action |
|---------|------|--------|
| js2py + user input | Critical | Check CVE-2024-28397 |
| Serialization with user data | Critical | Test for RCE |
| yaml.load() no Loader | Critical | Test code execution |
| Flask debug=True | High | Check Werkzeug debugger |
| Hardcoded secret_key | High | Try session forgery |
| SQL string building | High | Test SQLi |
| Template from user input | High | Test SSTI |
