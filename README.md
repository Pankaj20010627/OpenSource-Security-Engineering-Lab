# Open-Source Security Engineering Lab

A hands-on, resource-conscious cybersecurity engineering lab built to practise Linux administration, endpoint monitoring, network detection, identity and access management, vulnerability assessment, and controlled penetration testing with open-source tools.

> **Project status:** Active build. The Ubuntu Server VM has been installed. SSH is enabled inside it. NetBird installation has been reported by the user, but peer connectivity has not yet been verified. Other services and integrations below are planned unless explicitly marked complete.

## Objectives

- Build and document a small, reproducible security operations (SOC) lab.
- Learn endpoint telemetry collection, alert triage, and detection engineering.
- Generate and analyse network security events.
- Practise identity, access, and zero-trust networking concepts.
- Perform authorised vulnerability assessment and penetration-testing exercises.
- Publish reproducible proof-of-concept (PoC) notes, configurations, and sanitised evidence.

## Lab architecture

The intended lab is split across virtual machines so that offensive testing, Windows endpoint telemetry, and security monitoring can be practised in a controlled environment.

| System | Purpose | Status |
|---|---|---|
| Ubuntu Server 24.04.5 LTS | Main Linux server; planned Docker host for security services | Installed |
| Kali Linux | Authorised security testing and validation | Planned |
| Windows 11 Pro | Windows endpoint telemetry and detection testing | Planned |
| Windows Server 2022 | Active Directory and Windows server security exercises | Planned |

### Planned security stack

| Component | Intended use | Status |
|---|---|---|
| Wazuh | SIEM/XDR, endpoint monitoring, alerting | Planned |
| Suricata | Network IDS/IPS and network threat detection | Planned |
| Zeek | Network security monitoring and protocol metadata | Planned |
| NetBird | WireGuard-based mesh VPN / zero-trust connectivity | Installed; connectivity not yet verified |
| Keycloak | Open-source identity and access management | Planned |
| OpenSearch | Search and analytics where required by the selected stack | To be evaluated |
| Greenbone Community Edition | Vulnerability management and scanning | Planned |
| MISP | Threat intelligence sharing and analysis | Planned |

The stack will be deployed incrementally. Components may be consolidated or changed as resource use and compatibility are tested.

## Host environment

| Item | Current environment |
|---|---|
| Laptop | HP Victus Gaming Laptop 15-fb0xxx |
| Host OS | Ubuntu Linux |
| Memory | 8 GB RAM |
| CPU architecture | x86_64 / AMD64 |
| Virtualisation UI | GNOME Boxes |
| Virtualisation backend | QEMU / libvirt |
| VM disk format | qcow2 (planned/current VM configuration) |
| Lab storage | Dedicated NTFS partition mounted at `/mnt/Cyb3r_lab` |

### Resource constraints

The host has 8 GB RAM, so this lab is deliberately designed for staged operation:

- Do not expect all four guest VMs and the full monitoring stack to run simultaneously.
- Start with one server VM and a small number of services.
- Measure memory, CPU, and disk usage before adding more components.
- Use lightweight or single-component exercises where a full deployment is too demanding.

## Current setup

### Completed / reported

- [x] Ubuntu Server 24.04.5 LTS VM installed.
- [x] OpenSSH server enabled and running inside Ubuntu Server.
- [x] NetBird installation reported complete (peer/management connectivity still needs validation).
- [x] Git repository structure created locally.

### Pending verification or implementation

- [ ] Verify the Ubuntu Server ISO checksum.
- [ ] Verify NetBird peer status and connectivity.
- [ ] Confirm VM storage paths and resource allocation.
- [ ] Establish a reliable host-to-guest administration path.
- [ ] Deploy Docker Engine and Compose inside the Ubuntu Server VM.
- [ ] Deploy Wazuh and validate endpoint enrolment.
- [ ] Add Suricata and Zeek telemetry.
- [ ] Build Kali and Windows test VMs.
- [ ] Add Keycloak and identity integration exercises.
- [ ] Add vulnerability-management and threat-intelligence exercises.
- [ ] Capture sanitised screenshots, logs, detections, and PoC reports.

A checkbox is marked complete only when the relevant step has been performed and verified.

## Repository layout

The repository is organised by implementation area:

```text
.
├── README.md
├── documentation/
├── infrastructure/
├── scripts/
└── security/
```

- `documentation/` — build notes, architecture, operating procedures, and PoC write-ups.
- `infrastructure/` — deployment definitions and configuration templates.
- `scripts/` — helper and automation scripts.
- `security/` — detection content, test cases, and security research notes.

More detailed subdirectories will be added as each component is implemented.

## Getting started

This repository is an evolving lab notebook and implementation project. Review the documentation before running scripts or deploying services.

1. Prepare an Ubuntu host with hardware virtualisation enabled.
2. Install GNOME Boxes / QEMU / libvirt or another supported hypervisor.
3. Create an Ubuntu Server 24.04 LTS guest with conservative CPU and memory allocation.
4. Configure SSH and verify administration access.
5. Deploy one security component at a time, recording configuration and resource use.
6. Add test endpoints only when the host has sufficient free resources.
7. Run exercises only against systems and networks you own or are explicitly authorised to assess.

Commands and deployment files will be documented alongside each implementation as they are validated.

## PoC and evidence standard

Each completed exercise should include:

- **Objective:** What security control or behaviour is being tested?
- **Environment:** VM, operating system, tool version, and network scope.
- **Procedure:** Reproducible steps and relevant configuration.
- **Evidence:** Sanitised screenshots, logs, alerts, or command output.
- **Analysis:** What happened, what it means, and any limitations.
- **Remediation:** Defensive recommendations or tuning performed.
- **Status:** Planned, in progress, tested, or verified.

Do not commit credentials, API keys, private keys, access tokens, personal data, or unredacted sensitive logs. Use example values in configuration templates and keep secrets outside version control.

## Safety and scope

All offensive-security activity in this repository is for authorised lab use, learning, and defensive validation. Keep intentionally vulnerable systems isolated from production networks. Do not scan, exploit, or access systems without explicit permission.

## Roadmap

- [ ] Phase 1 — Virtualisation, storage, networking, and Ubuntu Server baseline
- [ ] Phase 2 — Docker/Compose and foundational server hardening
- [ ] Phase 3 — Wazuh manager and first endpoint
- [ ] Phase 4 — Suricata and Zeek network telemetry
- [ ] Phase 5 — Kali and Windows test endpoints
- [ ] Phase 6 — Keycloak identity and NetBird access controls
- [ ] Phase 7 — Vulnerability management and threat intelligence
- [ ] Phase 8 — Detection engineering, incident-response exercises, and PoC reports
- [ ] Phase 9 — Cloud extension and final architecture documentation

## Contributing

This is a personal learning and portfolio project. Suggestions, issue reports, and improvements are welcome. Please include reproducible steps and avoid sharing secrets or sensitive operational data.

## Disclaimer

This project is provided for educational and defensive security purposes. The maintainer is responsible for ensuring that all testing is authorised and complies with applicable laws and policies.
