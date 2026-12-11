# Architecture & Module Deep-Dive

This page documents the technical design of each module in `PrivateCloudAdvanced.ipynb`.

---

## 1. Remote Orchestration (Cells 1–2)
Because Google Colab runs in an ephemeral container without kernel `/dev/net/tun` privileges, Tailscale is started in **userspace networking mode**:
* `tailscaled --tun=userspace-networking --socks5-server=localhost:1055`
* `HTTP_PROXY` and `HTTPS_PROXY` are set to `socks5h://localhost:1055`, routing `proxmoxer`, `curl`, and `OpenTofu` traffic over the Tailnet without exposing Proxmox port `8006` to the public internet.

---

## 2. Track 1: Multi-Tenant SDN, Firewall & RBAC (Cells 6–7)
* **Network Segmentation:** Creates a Proxmox SDN Simple Zone (`tenantz`) with two isolated VNets (`vnetA`: `10.10.1.0/24`, `vnetB`: `10.10.2.0/24`). Both VNets enable `isolate-ports=1` (blocking L2 lateral movement) and `snat=1` (allowing outbound internet access).
* **L3 Cross-Tenant Firewall:** Enables the container firewall on `LXC 500` and `LXC 501` and injects explicit `IN` and `OUT` `DROP` rules blocking traffic between `10.10.1.0/24` and `10.10.2.0/24`.
* **Least-Privilege RBAC:** Creates `tenant-a@pve` and `tenant-b@pve` in the Proxmox VE authentication realm (`pve`) and binds them exclusively to `/pool/tenant-a` and `/pool/tenant-b` with the `PVEVMUser` role (`propagate=1`). Each tenant has zero visibility into the other tenant's containers or host-level settings.

---

## 3. Track 2: Declarative IaC & Automated Hardening (Cells 8–9)
* **OpenTofu (`bpg/proxmox` v0.125.2):** Replaces imperative API calls with a declarative `proxmox-iac/main.tf` configuration managing `LXC 502` (`tenant-iac-01`, `10.10.1.20/24`) inside `tenant-a` on `vnetA` with unprivileged isolation and firewall enabled.
* **API-Driven Ansible (`proxmox-iac/harden_tenant.yml`):** Executes locally (`connection: local`) over the SOCKS5 proxy using environment variables (`PVE_AUTH_HEADER`, `PVE_BASE_URL`) and `no_log: true` so no tokens are written to disk or printed in logs. Enforces:
  1. `enable=1`, `policy_in=DROP`, `policy_out=ACCEPT`
  2. Inbound and outbound `DROP` rules for `10.10.2.0/24`
  3. Clean baseline snapshot (`hardened-baseline`)

---

## 4. Track 3: Forensic Incident Response Loop (Cell 10)
Upgrades the basic compliance scanner into a full IR workflow on `LXC 502`:
1. **Detect:** Audits firewall rules for enabled `ACCEPT` rules with `0.0.0.0/0` or empty source.
2. **Preserve:** Captures a timestamped Proxmox snapshot (`forensic-YYYYMMDD-HHMMSS`) *before* altering container state so volatile/filesystem state is preserved for investigation.
3. **Remediate:** Disables the non-compliant rule (`enable=0`) rather than deleting it, preserving the audit trail.
4. **Alert:** Formats an incident summary and posts to Discord/Slack via `WEBHOOK_URL` (explicitly bypassing the Tailscale SOCKS5 proxy for external HTTPS delivery).

---

## 5. Track 4: Metrics-Driven Reactive Auto-Scaling (Cell 11)
Polls `nodes/{node}/lxc/502/status/current` over configurable intervals against 75% CPU and RAM thresholds. When breached, dynamically updates `cores` and `memory` via `config.put()` without rebooting the container, then re-queries `config.get()` to verify the new allocation (`2 vCPU / 1024 MB RAM`).

---

## 6. Master Teardown (Cell 12)
Deletes resources strictly in reverse dependency order to prevent Proxmox lock/dependency errors:
1. `tofu destroy -auto-approve` (`LXC 502`)
2. API stop & purge fallback (`LXC 500`, `501`, `502`)
3. Scoped RBAC users (`tenant-a@pve`, `tenant-b@pve`)
4. Resource pools (`tenant-a`, `tenant-b`)
5. SDN Subnets → VNets (`vnetA`, `vnetB`) → Zone (`tenantz`) → Apply SDN (`cluster.sdn.put()`)