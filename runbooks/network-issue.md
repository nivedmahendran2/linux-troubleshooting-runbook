# Runbook: Network / DNS Issue

## Symptoms
- Timeouts, "name or service not known", cannot reach upstream.

## Diagnose
```bash
ip a; ip r                  # interface/route
ping -c3 <gateway>          # L3 local
ping -c3 1.1.1.1            # internet without DNS
dig +short example.com      # DNS
ss -ltnp / ss -tunap        # listeners/conns
curl -v http://<host>:<port>/health
sudo iptables -S / ufw status  # firewall
```

## Fix
- DNS: fix `/etc/resolv.conf` or resolver; restart systemd-resolved if used.
- Route/firewall: correct rule/gateway/security group.
- Service bind: ensure app listens on right address/port.

## Verify
- Name resolves, port reachable, health endpoint OK.

## Prevent
- Monitor DNS/endpoint, document SG/firewall rules, config management.
