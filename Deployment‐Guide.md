# End-to-End Deployment Guide

## Prerequisites
* **Proxmox VE Host:** Linux kernel with BTF enabled (`/sys/kernel/btf/vmlinux`), Python 3, `tcpdump`, `curl`, `tar`, `git`.
* **External Services:** Neon PostgreSQL (`PG_CONN_STR`), Tailscale OAuth Client (`TS_OAUTH_CLIENT_ID`, `TS_OAUTH_SECRET`), Proxmox API Token (`PVE_API_URL`, `PVE_TOKEN_ID`, `PVE_TOKEN_SECRET`).

---

## Phase 1–2: SDN, OpenTofu & CI/CD
1. In Proxmox VE, create SDN Simple Zone `tenantZ`, VNet `vnetA`, and Subnet `10.10.1.0/24` (Gateway `10.10.1.1`, SNAT enabled). Apply SDN and enable the Datacenter Firewall.
2. Configure GitHub Secrets and push to trigger `.github/workflows/devsecops.yml` (Checkov → Tailscale OAuth → OpenTofu → Ansible `harden_tenant.yml` → `pct snapshot 502 hardened-baseline` → SLSA L3 provenance).

---

## Phase 3–4: SPIFFE/SPIRE & OpenBao
* **SPIRE (`v1.11.2`):** Start `spire-server.service` (`trust_domain = "proxmox.lab"`), mint a join token for `spiffe://proxmox.lab/node/lxc-502`, register `spiffe://proxmox.lab/tenant-a/app`, and run `spire-agent` inside `LXC 502`.
* **OpenBao (`v2.7.3`):** Initialize and unseal Raft storage (`openbao.service`), enable `auth/jwt` bound to `https://token.actions.githubusercontent.com`, and configure the internal `proxmox.lab Root CA` PKI engine (`max_ttl="24h"`).

---

## Phase 5–6: Cilium Tetragon & Anti-Poisoning XAI-IDS
```bash
# Install Tetragon v1.8.0 and load static secret-protection policy
mkdir -p /etc/tetragon/tetragon.tp.d
cp policies/tetragon/enforce-secret-block.yaml /etc/tetragon/tetragon.tp.d/
systemctl restart tetragon.service

# Deploy Anti-Poisoning Autoencoder XAI-IDS
mkdir -p /opt/xai-ids
cp scripts/dl_xai_ids.py /opt/xai-ids/dl_xai_ids.py
chmod +x /opt/xai-ids/dl_xai_ids.py
systemctl enable --now xai-ids-vneta.service
```

---

## Phase 7–9: SOAR Responder, OSCAL SSP & v3 XAI-to-eBPF Synthesizer
```bash
# Deploy Weaponization-Proof SOAR Responder
cp scripts/soar_responder.py /opt/xai-ids/soar_responder.py
chmod +x /opt/xai-ids/soar_responder.py
systemctl enable --now soar-responder.service

# Deploy v3 Zero-Hallucination XAI-to-eBPF Synthesizer
cp scripts/xai_ebpf_synthesizer.py /opt/xai-ids/xai_ebpf_synthesizer.py
chmod +x /opt/xai-ids/xai_ebpf_synthesizer.py
systemctl enable --now xai-ebpf-synth.service

# Generate Live NIST 800-53 Rev. 5 OSCAL 1.1.2 SSP
cp scripts/generate_live_oscal_ssp.py /opt/xai-ids/generate_live_oscal_ssp.py
python3 /opt/xai-ids/generate_live_oscal_ssp.py
```