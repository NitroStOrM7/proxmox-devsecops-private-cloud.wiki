# Architecture & Technology Stack

This platform is structured into ten integrated layers, each mapped directly to **NIST SP 800-53 Rev. 5** security controls.

## System Layer Breakdown

| Layer | Technology | Role in Private Cloud | NIST 800-53 |
| :--- | :--- | :--- | :--- |
| **IaC & Remote State** | OpenTofu (`main.tf`) + Neon PostgreSQL | Declarative provisioning of unprivileged `LXC 502` with remote state locking | `CM-2`, `CM-3` |
| **CI/CD & Supply Chain** | GitHub Actions, Checkov, SLSA L3, Tailscale OAuth | Fail-closed IaC security gating, signed build provenance, zero-expiring OAuth tunnel | `SA-11`, `SR-3` |
| **Network & Compute** | Proxmox VE, SDN (`vnetA`), Unprivileged `LXC 502` | Multi-tenant subnet isolation (`10.10.1.0/24`) with default-deny firewalling | `AC-6`, `SC-7` |
| **Hardening & Baseline** | Ansible (`harden_tenant.yml`) + `pct snapshot` | Automated OS hardening and immutable `hardened-baseline` snapshot | `CM-6` |
| **Workload Identity** | SPIFFE / SPIRE `v1.11.2` (`proxmox.lab`) | Cryptographic mTLS workload SVIDs (`spiffe://proxmox.lab/tenant-a/app`) | `IA-3`, `SC-8` |
| **Secrets & Internal PKI** | OpenBao `v2.7.3` (Raft + GitHub OIDC) | Zero static CI/CD secrets; internal `proxmox.lab` Root CA (1h–24h certs) | `IA-5`, `SC-12` |
| **Kernel Enforcement** | Cilium Tetragon `v1.8.0` (eBPF) | Real-time `fd_install` and `tcp_connect` kprobe hooking with kernel-level `SIGKILL` | `AC-3`, `SI-7` |
| **Explainable ML-IDS** | `OnlineAutoencoder-6-3-6` (`dl_xai_ids.py`) | Live `vnetA` anomaly detection, MSE XAI, safe-margin gate (`< 12.0`), `±0.15` weight clamp | `SI-4` |
| **XAI-to-eBPF Synthesis** | Policy Synthesizer v3 (`xai_ebpf_synthesizer.py`) | Zero-LLM deterministic `tcp_connect` containment scoped by NetNS, CIDR, and SPIRE allowlist | `SC-7`, `IR-4` |
| **Automated Response** | SOAR Responder (`soar_responder.py`) | Automated Proxmox forensic snapshots with a 3-layer anti-weaponization circuit breaker | `IR-4` |
| **Continuous Compliance** | Live OSCAL 1.1.2 SSP (`generate_live_oscal_ssp.py`) | Queries live host services to emit machine-readable NIST 800-53 SSP JSON | `CA-7`, `PL-2` |

---

## Multi-Tenant Isolation Model
* **Network Layer:** Proxmox SDN zone `tenantZ` isolates `vnetA` (`10.10.1.0/24`, gateway `10.10.1.1`, SNAT enabled) with Datacenter Firewalling enforced.
* **Compute Layer:** `LXC 502` runs as an unprivileged container (`unprivileged = true`) with UID/GID remapping.
* **Kernel Layer:** Cilium Tetragon dynamically binds runtime enforcement to `LXC 502`'s Linux Network Namespace inode (`matchNamespaces`), guaranteeing zero blast radius on the Proxmox host or sibling tenants.