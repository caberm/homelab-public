# Hardening Proxmox and recovering from a firewall lockout

December 1, 2026

Before adding more workloads, I checked whether my existing lab could recover from a shutdown and whether its management access was adequately protected.

## What changed

The host rebooted successfully, storage mounted, and the Wazuh VM started automatically. Both drives passed SMART checks, including a short HDD self-test. The age of the bulk drive makes independent backups a priority despite those results. I also recorded temperatures and tried dynamic CPU frequency scaling; I haven't measured power savings yet.

I moved SSH to key-only authentication, rotated the initial administrator password, configured web MFA, and enabled the Proxmox host firewall. Fresh key-based SSH succeeded and password-only authentication was rejected.

## A firewall change that went wrong

While rearranging live firewall rules, I put a deny rule ahead of its corresponding allow rule and lost access to the web interface. New SSH connections also failed. A timed rollback I had armed beforehand executed successfully, and access returned without a host reboot.

I corrected the rule order with enforcement disabled, reactivated the firewall under another rollback timer, and checked the running IPv4 and IPv6 rules. Authorized connectivity passed. I still need to test rejection from an independent unauthorized source.

The main lesson was to stage and review the full policy before activation rather than reorder live rules. I've documented the recovery procedure privately so I can repeat it.

## SIEM verification

All four Wazuh services were active after the changes. I confirmed that the syslog listener was running and that recent Palo Alto policy-deny events had been decoded into alerts. A fresh dashboard search is still outstanding.

Next: independent backups and a restore exercise, negative firewall tests, and power measurements for UPS sizing.
