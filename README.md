# KubeHive free blocklist

Attacking IP addresses seen by our own honeypot sensors in several regions over the last 7 days: the
1,000 with the highest score. Research scanners are never listed. Updated every day.

- **List:** [`kubehive.txt`](kubehive.txt), one address per line, ready for a firewall, ipset or a SIEM.
- **Why an address is listed:** `https://kubehive.net/ip/<address>` shows what it did, when, against which services.
- **False positive?** https://kubehive.net/delist
- **What attackers type:** https://kubehive.net/scripts, real sessions explained step by step.
- **More:** service lists (SSH, RDP, NAS, VPN...), other firewall formats and an API, free, at https://kubehive.net/lists
- **Domain lists for DNS filters:** [`domains/`](domains/) as plain domains, hosts and AdGuard/uBlock: malware hosts, phishing
  and wallet drainers (180 names). Rules, RPZ, Unbound and dnsmasq formats: https://kubehive.net/lists#domains

KubeHive is a personal project: no ads, nothing for sale.

## Yesterday (2027-01-01)

| | |
|---|---|
| Attacking IPs | 1,461 |
| New attacking IPs | 792 |
| New malware files | 2 |

Every day in detail: https://kubehive.net/daily

## Licence

CC BY 4.0: free to use, also commercially, citing "KubeHive (https://kubehive.net)".

Last update: 2027-01-02 02:30 UTC
