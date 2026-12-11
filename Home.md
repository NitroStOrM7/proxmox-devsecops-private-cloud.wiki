# Proxmox VE Zero-Trust DevSecOps Private Cloud — Architecture Wiki

This Wiki documents the design decisions, threat models, and live verification proof for the **Proxmox VE Zero-Trust DevSecOps Private Cloud**. For step-by-step installation and replication commands, see the repository [`README.md`](https://github.com/NitroStOrM7/proxmox-devsecops-private-cloud/blob/main/README.md).

## 8-Layer Defense-in-Depth Stack

| Layer | Component | Implementation | NIST 800-53 |
| :--- | :--- | :--- | :--- |
| **1. IaC & Remote State** | OpenTofu + Neon PostgreSQL | Declarative LXC `502` provisioning with remote state locking | `CM-2`, `CM-3` |
| **2. Supply Chain & CI/CD** | GitHub Actions, Checkov, SLSA L3, Tailscale OAuth | Fail-closed IaC gating, signed build provenance, non-expiring OAuth tunnel | `SA-11`, `SR-3` |
| **3. Network & Isolation** | Proxmox SDN (`vnetA`) + Unprivileged LXC `502` | Multi-tenant subnet (`10.10.1.0/24`) with default-deny firewalling | `AC-6`, `SC-7` |
| **4. Workload Identity** | SPIFFE / SPIRE `v1.11.2` | Cryptographic mTLS SVIDs (`spiffe://proxmox.lab/tenant-a/app`); rejects unauthenticated clients (`SSL alert 116`) | `IA-3`, `SC-8` |
| **5. Secrets & Internal PKI** | OpenBao `v2.7.3` (Raft + GitHub OIDC) | Zero static CI/CD secrets; internal `proxmox.lab` Root CA issuing 1h–24h certs | `IA-5`, `SC-12` |
| **6. Kernel Enforcement** | Cilium Tetragon `v1.8.0` (eBPF) | Real-time `fd_install` kprobe with kernel-level `SIGKILL` | `AC-3`, `SI-7` |
| **7. Explainable ML-IDS** | `OnlineAutoencoder-6-3-6` (`dl_xai_ids.py`) | Live `vnetA` anomaly detection, benign concept-drift adaptation, and MSE XAI attribution | `SI-4` |
| **8. Automated SOAR & Compliance** | `soar_responder.py` + `generate_live_oscal_ssp.py` | Forensic LXC snapshotting with 3-layer circuit breaker + live OSCAL 1.1.2 SSP | `IR-4`, `CA-7` |

## Wiki Navigation
* **[Runtime Defense & SOAR](Runtime-Defense-and-SOAR)** — Deep-Learning Autoencoder XAI-IDS and anti-weaponization circuit breaker proof.
* **[Kernel Enforcement & Zero-Trust PKI](Kernel-Enforcement-and-Zero-Trust-PKI)** — Cilium Tetragon eBPF `SIGKILL` and OpenBao OIDC/PKI proof.
* **[Continuous Compliance (OSCAL)](Continuous-Compliance-OSCAL)** — Live NIST 800-53 Rev. 5 OSCAL 1.1.2 SSP evidence.
