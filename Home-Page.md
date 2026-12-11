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


---

Core Modules
Module 1: Automated Private Cloud Provisioning (IaC & Lifecycle)
Demonstrates core NIST cloud computing characteristics programmatically:

Resource Pooling: Queries live hypervisor CPU, memory, and storage pool metrics.

On-Demand Self-Service: Provisions isolated, unprivileged LXC tenant workloads with dedicated storage volumes and firewall-enabled network interfaces.

Rapid Elasticity: Scales workloads horizontally by cloning active tenant instances via API.

Clean Deprovisioning: Stops and purges provisioned resources to prevent infrastructure sprawl.

Module 2: Private Cloud Security & Misconfiguration Scanner
Audits the live Proxmox VE environment and outputs a Pass/Fail compliance report:

Network Exposure: Detects overly permissive 0.0.0.0/0 inbound firewall rules.

IAM & Access Control: Audits Proxmox API tokens for missing Privilege Separation (privsep).

Workload Isolation: Verifies that tenant containers run in unprivileged mode.

Automated Remediation: Programmatically disables non-compliant firewall rules via the Proxmox API and re-verifies compliance.


