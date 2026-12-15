# linux-troubleshooting-runbook

Personal runbooks for common Linux issues I keep running into. The format is simple so I can actually use it during an incident: symptoms → diagnose → fix → verify → prevent.

## Runbooks
- [High CPU / load](runbooks/high-cpu.md)
- [Disk full / inode exhaustion](runbooks/disk-full.md)
- [Service down (systemd)](runbooks/service-down-systemd.md)
- [Network / DNS issue](runbooks/network-issue.md)

## Template (for new runbooks)
```md
# Runbook: <issue>

## Symptoms
## Diagnose (commands)
## Fix
## Verify
## Prevent
```

## Why
When something breaks, the hard part is usually not the fix — it's remembering the right checks in the right order. Writing it down keeps the response consistent.

## TODO
- add: OOM, high memory, permission denied, slow disk I/O
- add a sample incident/RCA note
