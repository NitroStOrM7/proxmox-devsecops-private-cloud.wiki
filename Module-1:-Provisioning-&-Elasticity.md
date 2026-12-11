# Module 1: Provisioning & Elasticity

This module covers the full infrastructure lifecycle—from imperative NIST cloud fundamentals to multi-tenant SDN segmentation, declarative OpenTofu IaC, and metrics-driven vertical auto-scaling.

---

## 1. Baseline NIST Cloud Lifecycle (Cells 3 & 5)
* **Resource Pooling:** Queries live node capacity (`12 vCPUs`, `15.55 GB RAM`, `local-lvm` storage).
* **On-Demand Self-Service:** Provisions an unprivileged Alpine Linux container (`LXC 500`, `tenant-app-01`, `1 vCPU / 512 MB RAM / 4 GB disk`) with firewall enabled.
* **Rapid Elasticity:** Performs a full clone (`LXC 500` → `LXC 501`, `tenant-app-02`) and boots both instances programmatically.
* **Clean Deprovisioning:** Stops and purges `500` and `501` to prevent resource sprawl.

---

## 2. Track 1: Multi-Tenant SDN & Scoped RBAC (Cells 6–7)
* **SDN Simple Zone (`tenantz`):** Creates two isolated VNets (`vnetA`: `10.10.1.0/24` and `vnetB`: `10.10.2.0/24`) with `isolate-ports=1` (blocking L2 lateral movement) and `snat=1` (outbound internet access).
* **Resource Pools:** Assigns `LXC 500` (`10.10.1.10/24`) to `tenant-a` and `LXC 501` (`10.10.2.10/24`) to `tenant-b`.
* **Least-Privilege RBAC:** Creates `tenant-a@pve` and `tenant-b@pve` in the `pve` realm and binds each user strictly to their respective pool (`/pool/tenant-a`, `/pool/tenant-b`) with the `PVEVMUser` role (`propagate=1`).

---

## 3. Track 2: Declarative Provisioning with OpenTofu (Cell 8)
Replaces imperative API calls with declarative state management using **OpenTofu v1.13.11** and the `bpg/proxmox` (`v0.125.2`) provider:
* Generates `proxmox-iac/main.tf` defining `LXC 502` (`tenant-iac-01`, `10.10.1.20/24`) in `tenant-a` on `vnetA`.
* Executes `tofu init` and `tofu apply -auto-approve` over the Tailscale SOCKS5 proxy, creating `LXC 502` in **5 seconds**.

---

## 4. Track 4: Metrics-Driven Reactive Auto-Scaling (Cell 11)
Polls live container telemetry from `nodes/proxmox/lxc/502/status/current` against **75% CPU** and **75% RAM** thresholds:
* When breached (demonstrated with a simulated `86.4%` CPU spike on Poll 3), dynamically scales `LXC 502` live via `config.put()` from **1 vCPU / 512 MB RAM** to **2 vCPUs / 1024 MB RAM** without rebooting.
* Re-queries `config.get()` to confirm the updated allocation.

---

## 5. Master Teardown (Cell 12)
Resets the entire Proxmox host in reverse dependency order to guarantee reproducibility:
1. `tofu destroy -auto-approve` (`LXC 502`)
2. API stop & purge (`LXC 500`, `501`, `502`)
3. Delete RBAC users (`tenant-a@pve`, `tenant-b@pve`)
4. Delete resource pools (`tenant-a`, `tenant-b`)
5. Delete SDN subnets → VNets (`vnetA`, `vnetB`) → Zone (`tenantz`) → Apply SDN