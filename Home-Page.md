# Private Cloud Provisioning & Security Auditing Controller

Charles Bates

---

## Project Overview
This project implements a remote **Private Cloud Orchestration and Security Auditing Plane** inside a **Google Colab** Python notebook. It connects securely to a locally hosted **Proxmox VE** private cloud using **Tailscale** (Zero-Trust Network Access) without exposing hypervisor management ports to the public internet.

The controller automates the full infrastructure lifecycle (provisioning, horizontal scaling, and teardown) while continuously auditing the environment for common private cloud misconfigurations and programmatically remediating them via the Proxmox REST API.

---

## System Architecture
```text
[Google Colab Notebook]
   ├── Module 1: IaC Provisioning & Elasticity (proxmoxer)
   └── Module 2: Security Scanner & Auto-Remediation
           │
           ▼  (HTTPS via localhost:1055 SOCKS5 Proxy)
[Tailscale Userspace Daemon] ══ Encrypted WireGuard Tunnel ══▶ [Proxmox VE Host (:8006)]
                                                                   ├── Compute (LXC Containers)
                                                                   ├── Network (Linux Bridge & Firewall)
                                                                   └── IAM (API Tokens & Privsep)
