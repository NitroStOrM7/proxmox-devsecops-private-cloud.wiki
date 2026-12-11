# Private Cloud DevSecOps Lab (Proxmox VE)

Welcome to the documentation for the **Private Cloud DevSecOps Lab**, an automated multi-tenant cloud orchestration, declarative IaC, forensic incident response, and auto-scaling pipeline built on **Proxmox VE 9.2.10** and remotely managed from **Google Colab** over a **Tailscale** userspace SOCKS5 proxy.

---

## Wiki Navigation

* **[[Architecture & Zero-Trust Setup]]** — Tailscale userspace networking, Colab Secrets management, and multi-tenant SDN/RBAC topology.
* **[[Module 1: Provisioning & Elasticity]]** — Baseline NIST cloud lifecycle, Multi-Tenant SDN (`tenantz`), declarative **OpenTofu** IaC (`LXC 502`), reactive vertical auto-scaling, and Master Teardown.
* **[[Module 2: Security Auditing & Remediation]]** — Compliance posture scanning, **Ansible** post-provisioning hardening, and automated forensic incident response (snapshot → remediate → alert).
* **[[Demo Results & Screenshots]]** — Verified execution logs, OpenTofu/Ansible outputs, forensic alert payloads, and troubleshooting notes.

---

## Project Pipeline Summary

| Phase | Cells | Capabilities | Tooling |
| :--- | :--- | :--- | :--- |
| **Control Plane** | 1–2 | Zero-trust Tailscale SOCKS5 tunnel + API authentication | Tailscale, `proxmoxer` |
| **Baseline Cloud Lifecycle** | 3, 5 | Resource pooling, LXC provisioning (`500`), elastic cloning (`501`), teardown | Python, Proxmox API |
| **Security Posture Audit** | 4 | `0.0.0.0/0` firewall check, API token `privsep` audit, unprivileged check | Python, `tabulate` |
| **Track 1: Multi-Tenant SDN & RBAC** | 6–7 | `tenantz` Simple Zone, `vnetA`/`vnetB` with SNAT, cross-tenant `DROP`, `PVEVMUser` scoping | Proxmox SDN, Firewall, RBAC |
| **Track 2: Declarative IaC & Hardening** | 8–9 | Declarative `LXC 502` provisioning + default-deny firewall & `hardened-baseline` snapshot | OpenTofu (`bpg/proxmox`), Ansible |
| **Track 3: Forensic IR & Alerting** | 10 | Drift detection, pre-remediation forensic snapshot, rule disablement, webhook alert | Python, Proxmox Snapshots |
| **Track 4: Reactive Auto-Scaling** | 11 | Live CPU/RAM telemetry polling + zero-reboot vertical scale-up (`2 vCPU / 1024 MB`) | Python, Proxmox API |
| **Master Teardown** | 12 | Reverse-dependency reset (`tofu destroy`, purge LXCs, remove RBAC/pools/SDN) | OpenTofu, Python |
