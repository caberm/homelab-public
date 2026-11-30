# Home Lab Build Log — Foundation Milestone

**Published:** November 29, 2026  
**Status:** First major milestone completed; expanded engineering backlog in progress.

## Why I'm building this

My goal is to build a realistic but manageable environment for strengthening security engineering skills: deploying infrastructure, designing trust boundaries, ingesting security telemetry, validating detections, and learning to operate and recover services. Longer term, it will also support local AI experiments and a small hybrid enterprise simulation.

## What I completed

### 1. Segmented network foundation

- Repurposed a Palo Alto PA-440 as the lab security boundary behind the existing household network.
- Configured lab routing, address translation and security policies.
- Tested essential connectivity and verified selected isolation boundaries.
- Began a VLAN-based design so management, SOC services, simulated endpoints and later AI/attack workloads can have distinct trust zones.

**Lesson:** Preserve management access and test policy effects from both permitted and denied paths before moving additional systems.

### 2. Proxmox hypervisor

- Repurposed an existing high-capacity workstation instead of buying a second server.
- Installed Proxmox on a dedicated system drive and configured separate bulk storage.
- Established a stable management network and began using a separate physical network connection for segmented guest traffic.

**Lesson:** Disk identification, boot method, network interface mapping and recovery paths need deliberate verification. Installation and cutover work belongs in the build journal.

### 3. First SOC service: Wazuh

- Created an isolated Ubuntu virtual machine for Wazuh.
- Installed the Wazuh components and accessed the dashboard.
- Configured firewall syslog ingestion and verified Palo Alto security events were arriving.
- Tested access boundaries and enabled service startup.

**Lesson:** A successful service installation is only the beginning. Real value comes from proving that expected events arrive, inspecting their structure, and validating the network and collection paths.

## What isn't finished

- **Recovery readiness:** A VM backup exists, but an independent backup target and tested restore are outstanding.
- **Always-on operation:** Hardware health, power consumption, UPS capacity, graceful shutdown and remote availability monitoring are not yet established.
- **Detection quality:** The rules-as-code workflow, sample event library, automated tests and tuning metrics are planned.
- **Endpoint and cloud visibility:** Windows/Sysmon, Active Directory and Azure telemetry are future phases.
- **Agentic workflows:** AI-assisted triage remains a design objective; agents will start with scoped, read-only access.

## Next engineering milestones

1. Baseline system health and recoverability, including a restore drill.
2. Introduce repeatable detection testing and a version-controlled rule pipeline.
3. Expand telemetry with a small, isolated Windows/Active Directory simulation.
4. Develop narrowly scoped remote access and operational monitoring.
5. Integrate Azure and local AI investigations as separate, measurable experiments.

## Principles I'll carry forward

- **Validate claims:** Distinguish observed results from plans.
- **Prioritize isolation:** Keep enterprise simulations and test traffic away from real household systems.
- **Build for recovery:** Backups and restore tests precede dependence on 24/7 services.
- **Explain decisions:** Record alternatives, troubleshooting, and lessons rather than only final screenshots.
- **Publish selectively:** Share sanitized patterns and artifacts, not private infrastructure details.

This is an initial progress update rather than a completed solution. Future posts will focus on specific engineering milestones, test results, failures and improvements.
