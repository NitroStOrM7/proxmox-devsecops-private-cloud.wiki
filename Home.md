# Proxmox VE Zero-Trust DevSecOps Private Cloud

A multi-tenant, self-defending private cloud built on **Proxmox VE** that demonstrates a complete, verifiable cloud security lifecycle: **Provision → Attest → Detect → Contain → Self-Heal**.

Rather than relying on manual firewall rules or risky LLM-generated security policies, this platform pairs Infrastructure as Code (**OpenTofu + Neon PostgreSQL**) and cryptographic workload identity (**SPIFFE/SPIRE + OpenBao**) with a **Zero-Hallucination XAI-to-eBPF Containment Engine (v3)** that compiles live neural network anomaly explanations directly into kernel-level **Cilium Tetragon** `TracingPolicies` with automatic TTL rollback.

---

## Core Lifecycle

1. **Provision (IaC & SDN):** GitHub Actions runs Checkov (fail-closed) and OpenTofu over a non-expiring Tailscale OAuth tunnel to deploy unprivileged `LXC 502` onto isolated SDN subnet `vnetA` (`10.10.1.0/24`), storing remote state in Neon PostgreSQL.
2. **Attest (Zero-Trust Identity):** Ansible hardens the container and takes an immutable baseline snapshot. **SPIFFE/SPIRE** issues rotating mTLS SVIDs (`spiffe://proxmox.lab/tenant-a/app`), while **OpenBao** provides GitHub OIDC auth and an internal Root CA.
3. **Detect (Anti-Poisoning XAI-IDS):** `OnlineAutoencoder-6-3-6` monitors live `vnetA` traffic in 5-second windows, producing per-feature MSE reconstruction explanations while resisting low-and-slow poisoning via a safe-margin training gate and golden-baseline weight clamping.
4. **Contain (Workload-Aware eBPF v3):** `xai_ebpf_synthesizer.py` deterministically compiles high-confidence recon alerts into a `tcp_connect` `SIGKILL` policy scoped to `LXC 502`'s live NetNS inode and CIDR—killing unauthorized processes (`137`) while exempting `/opt/spire/bin/spire-agent` (`0`) and leaving the host untouched (`0`).
5. **Self-Heal & Comply:** Policies automatically unload after 45 seconds (`tetra_hotunload`), a weaponization-proof SOAR daemon captures forensic snapshots, and `generate_live_oscal_ssp.py` emits continuous **NIST 800-53 Rev. 5 OSCAL 1.1.2** compliance evidence.

---

## Quick Navigation
* **[Architecture & Stack](Architecture-and-Stack)** — Full component breakdown and NIST 800-53 control mapping.
* **[XAI-to-eBPF Containment (v3)](XAI-to-eBPF-v3)** — Deep dive into the deterministic policy compiler and anti-poisoning defenses.
* **[Deployment Guide](Deployment-Guide)** — Step-by-step replication instructions for Phases 1–9.
* **[Results & Verification](Results-and-Verification)** — Live 5-stage containment proof, audit logs, and known limitations.
