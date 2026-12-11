# Private Cloud DevSecOps Lab (Proxmox VE)

Welcome to the documentation for the **Private Cloud DevSecOps Lab**, an automated multi-tenant cloud orchestration, declarative IaC, shift-left security, forensic incident response, and continuous compliance pipeline built on **Proxmox VE 9.2.10**. The environment is managed both interactively via **Google Colab** (over a Tailscale userspace SOCKS5 proxy) and autonomously via **GitHub Actions CI/CD** with **Neon PostgreSQL** remote state and **NIST OSCAL 1.1.2** compliance reporting.

---

## Wiki Navigation

- **[[Architecture & Zero-Trust Setup]]** — Tailscale zero-exposure networking (Colab SOCKS5 & GitHub Actions ephemeral runner), Secrets management, Neon remote state, and multi-tenant SDN/RBAC topology.
- **[[Module 1: Provisioning & Elasticity]]** — Baseline NIST cloud lifecycle, Multi-Tenant SDN (`tenantz`), declarative **OpenTofu** IaC (`LXC 502`), reactive vertical auto-scaling, and Master Teardown.
- **[[Module 2: Security Auditing & Remediation]]** — Compliance posture scanning, **Ansible** post-provisioning hardening, and automated forensic incident response (snapshot → remediate → alert).
- **[[Module 3: CI/CD, Policy-as-Code & OSCAL]]** — GitHub Actions pipeline (`.github/workflows/devsecops.yml`), Gitleaks, custom **Checkov** PR gates (`CKV_PROXMOX_1`, `CKV_PROXMOX_2`), and automated **NIST OSCAL 1.1.2** JSON artifacts (`AC-6`, `SC-7`).
- **[[Demo Results & Screenshots]]** — Verified execution logs, Checkov PR blocking proof, OSCAL artifacts, OpenTofu/Ansible outputs, forensic alert payloads, and troubleshooting notes.

---

## Project Pipeline Summary

| Phase | Source / Cells | Capabilities | Tooling |
| :--- | :--- | :--- | :--- |
| **Control Plane** | Cells 1–2 | Zero-trust Tailscale SOCKS5 tunnel + API authentication | Tailscale, `proxmoxer` |
| **Baseline Cloud Lifecycle** | Cells 3, 5 | Resource pooling, LXC provisioning (`500`), elastic cloning (`501`), teardown | Python, Proxmox API |
| **Security Posture Audit** | Cell 4 | `0.0.0.0/0` firewall check, API token `privsep` audit, unprivileged check | Python, `tabulate` |
| **Track 1: Multi-Tenant SDN & RBAC** | Cells 6–7 | `tenantz` Simple Zone, `vnetA`/`vnetB` with SNAT & L2 isolation, cross-tenant `DROP`, `PVEVMUser` scoping | Proxmox SDN, Firewall, RBAC |
| **Track 2: Declarative IaC & Hardening** | Cells 8–9 / `terraform/` | Declarative `LXC 502` provisioning + default-deny firewall & `hardened-baseline` snapshot | OpenTofu (`bpg/proxmox`), Ansible |
| **Track 3: Forensic IR & Alerting** | Cell 10 | Drift detection, pre-remediation forensic snapshot, rule disablement, webhook alert | Python, Proxmox Snapshots |
| **Track 4: Reactive Auto-Scaling** | Cell 11 | Live CPU/RAM telemetry polling + zero-reboot vertical scale-up (`2 vCPU / 1024 MB`) | Python, Proxmox API |
| **Track 5: Stateful CI/CD & Policy Gates** | `.github/workflows/` | Automated PR/push pipeline, Gitleaks, `ansible-lint`, custom Checkov gates, persistent remote state & locking | GitHub Actions, Checkov, Tailscale, Neon Postgres |
| **Track 6: Continuous Compliance (OSCAL)** | `scripts/` | Automated Checkov-to-OSCAL 1.1.2 JSON assessment reports mapped to NIST SP 800-53 (`AC-6`, `SC-7`) | Python, NIST OSCAL 1.1.2 |
| **Master Teardown** | Cell 12 | Reverse-dependency reset (`tofu destroy`, purge LXCs, remove RBAC/pools/SDN) | OpenTofu, Python |
