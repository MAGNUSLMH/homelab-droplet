# homelab : A01 - Basic Security Measures
Date: 29 December 2026

## Description
Even though DigitalOcean has its own protective measures against malicious attacks such as Denial of Service (DoS), access control and HTTPS still secure server access and protect data.

## Plan
Currently, I adopt two types of protection:

### A. Lock down access (SSH)
| Measure | Purpose | Remark |
| --- | --- | --- |
| Use SSH keys for login, set `PasswordAuthentication` and `PermitRootLogin` to no | Keys are stored locally; Brute forcing is virtually impossible | OpenSSH uses a "first match wins" rule; add prefix 00- to override existing rules. and verify with `sshd -T` |
* Note: Linux drop-in directories (*.d/) uses a "last match wins" rule.

### B. Expose only the ports you need
| Measure | Purpose | Remark |
| --- | --- | --- |
| Turn on a DigitalOcean Cloud Firewall | Reduce malicious traffic targeted towards droplet's public IP | Inbound rules: origin traffic limited to Cloudflare IPs at TCP 80 & 443; all IPs at TCP 22 SSH (No stable VPN at hand; Domestic IP changes) |
| Install fail2ban; repeated login probes get blocked automatically | Minimise unauthorised access from TCP 22 SSH | Configured in `/etc/fail2ban/jail.local` with `backend = systemd`, `maxretry = 5`, `findtime = 10m`, `bantime = 1h`, and `ignoreip = 127.0.0.1/8 ::1` so the server never bans itself |

Some measures have not yet been implemented for practical reasons:
| Measure | Purpose | Reason for putting off |
| --- | --- | --- |
| Keep databases and internal app ports bound to 127.0.0.1 | Completely prevent unauthorised access | No databases or internal services are hosted on this droplet yet; rule will apply once apps migrate |

## Conclusion
Different servers have different security approaches, and sometimes a precaution is inapplicable for practical reasons. Adding an extra layer of protection on top of the service provider's defenses fills in the obvious security gaps.