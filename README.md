# Home Lab | Security Engineering & Detection Research

A continuously evolving, self-hosted environment for practicing **security infrastructure, detection engineering, incident response, automation, and hybrid-cloud architecture**.

I'm building this lab to learn by doing: design a system, implement it, validate its security controls, document failures and tradeoffs, and improve the result. The goal is a reproducible engineering portfolio, not just a collection of installed tools.

> **December 2026:** Network and SIEM foundation operational. Host management hardened; backup restoration is the next priority.

## Current progress

| Area | Status | What has been verified |
| --- | --- | --- |
| Perimeter and segmentation | **Implemented** | Lab network behind a Palo Alto firewall; tested connectivity and isolation boundaries |
| Virtualization | **Implemented** | Proxmox installed on repurposed workstation hardware and accessible through its management interface |
| Security monitoring | **Implemented** | Wazuh deployed in an isolated VM; dashboard available |
| Firewall telemetry | **Implemented** | Palo Alto syslog delivered to the SIEM and security events visible |
| Host management security | **Implemented** | Key-only SSH, web MFA, active host firewall and tested rollback; independent deny tests pending |
| Backups and recovery | **In progress** | Initial VM backup performed; independent backup storage and restore testing remain |
| Detection-as-code | **Planned** | Versioned rules, representative test events, CI checks and tuning |
| Agent-assisted SOC | **Planned** | Scoped, read-only investigations and human-approved response actions |
| Hybrid identity and Azure | **Planned** | Local Active Directory, simulated enterprise endpoints and an Azure sandbox |
| Remote access and media | **Planned** | Tailscale administration and Jellyfin self-hosted streaming |

**Status definitions:** Implemented = built and validated for the stated scope. In progress = some work completed, additional validation required. Planned = design/backlog only.

## Architecture at a glance

- **Network edge:** Palo Alto PA-440, separate from the household network.
- **Compute:** Proxmox VE on a repurposed workstation.
- **Monitoring:** Wazuh SIEM receiving firewall telemetry.
- **Storage:** Local virtualization and bulk storage; resilience improvements are a priority.

The lab remains physically compact and will grow in stages based on learning value, power use and reliability.

## Engineering roadmap

1. **Reliability first:** Hardware health, power measurement, UPS sizing, independent backups, restore exercises and external availability monitoring.
2. **Detection engineering:** Windows/Linux endpoint ingestion, detection hypotheses, reusable rules, tuning and a tested detection-as-code pipeline.
3. **Enterprise simulation:** Segmented Active Directory environment, Windows endpoints, synthetic identity attacks, then Azure networking and hybrid identity.
4. **AI-assisted SOC:** Local model experiments, read-only SIEM access, investigation workflows, evaluation and analyst approval for response.
5. **Self-hosted operations:** Secure Tailscale access, Jellyfin, service observability and documented lifecycle management.
6. **Network security monitoring:** Evaluate packet capture and tools such as Zeek, Suricata and Security Onion.

## How I document work

Each completed project should include its **objective, design decisions, implementation notes, validation evidence, problems encountered, remediation, and lessons learned**. Configurations and sample events will be sanitized before being published.

- [December 1: Host hardening and firewall recovery](updates/2026-12-infrastructure-hardening.md)
- [November: Foundation build](updates/2026-11-foundation-status.md)

The [cybersecurity portfolio setup guide](updates/2026-11-portfolio-setup.md) documents the public site, custom domain, and design choices.

## Publication and safety

This repository is a curated public portfolio. Administrative credentials, private keys, live configurations, internal addressing, sensitive logs and unreviewed exports are intentionally excluded. Some lab documentation remains private.

---

*Built and maintained by Christian Bermudez. Work in progress; updates will reflect verified milestones.*
