# Runbook: Disk Full / Inode Exhaustion

## Symptoms
- "No space left on device", services failing to write, login issues.

## Diagnose
```bash
df -h                       # which filesystem
df -i                       # inode exhaustion?
du -sh /* 2>/dev/null | sort -h | tail
du -sh /var/log/* | sort -h | tail
lsof +L1                    # deleted files still held open
journalctl --disk-usage
```

## Fix
- Free space: rotate/vacuum logs `journalctl --vacuum-time=7d`, remove old artifacts.
- If deleted-but-open: restart the holding process.
- If inodes: remove many small files (sessions/tmp).

## Verify
`df -h` / `df -i` below threshold; affected service healthy.

## Prevent
- Log rotation, disk alerts at 80%, separate /var partition, retention policy.
