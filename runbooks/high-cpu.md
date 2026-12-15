# Runbook: High CPU / Load

## Symptoms
- Alerts: HighCPU; slow responses; load average >> CPU cores.

## Diagnose
```bash
uptime                      # load trend
top / htop                  # which process
ps -eo pid,pcpu,pmem,comm --sort=-pcpu | head
mpstat -P ALL 1 5           # per-core
pidstat 1 5                 # per-process over time
strace -p <PID> -c -s 5     # syscall hotspot (careful in prod)
```

## Fix
- Confirm it's not a legit batch job.
- Short-term: `renice +10 -p <PID>` or restart the runaway service.
- Long-term: fix app loop/query, cap with systemd `CPUQuota=`, scale out.

## Verify
- Load drops, alert clears, service latency normal.

## Prevent
- CPU alerts with runbook link; resource limits (systemd/cgroup/k8s); load tests.
