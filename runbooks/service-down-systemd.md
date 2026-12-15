# Runbook: Service Down (systemd)

## Symptoms
- Health check fails; port not listening; alert InstanceDown/service down.

## Diagnose
```bash
systemctl status <svc> -l
journalctl -u <svc> -n 100 --no-pager
ss -ltnp | grep <port>      # port conflict?
# check config, perms, env, recent deploy
```

## Fix
- Fix root cause (bad config, missing dep, port conflict, permission).
- `systemctl restart <svc>` then confirm `active (running)`.

## Verify
- `systemctl is-active <svc>`, endpoint responds, no new errors in logs.

## Prevent
- Health checks, `Restart=on-failure`, pre-deploy config test, runbook per service.
