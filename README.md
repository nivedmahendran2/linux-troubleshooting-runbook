# linux-troubleshooting-runbook

Practical Linux troubleshooting runbooks for common production incidents. Each: symptoms → checks/commands → fix → verify → prevent.

## What it covers
- High CPU/load
- Disk full / inode exhaustion
- Service down (systemd)
- Out of memory (OOM)
- DNS / network connectivity issues
- High memory usage
- Permission denied / sudo issues

## Tech stack
- Markdown runbooks + Bash snippets

## Runbook template
1. **Symptoms**
2. **Impact / severity**
3. **Diagnose** (commands)
4. **Fix**
5. **Verify**
6. **Prevent / follow-ups**

## Quick start
Browse the `runbooks/` folder and use the template for new incidents.

## README outline / next
- [ ] add runbooks/*.md per scenario
- [ ] command cheat sheet
- [ ] sample incident + RCA note

## Resume bullet
Authored Linux troubleshooting runbooks (CPU, disk, systemd, network, OOM) with diagnosis/fix/verify steps to standardize incident response.
