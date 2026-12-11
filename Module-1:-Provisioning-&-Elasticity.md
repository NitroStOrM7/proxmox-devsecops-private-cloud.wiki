# Module 1: Automated Private Cloud Provisioning & Elasticity

This module automates core NIST cloud computing characteristics on Proxmox VE using Python (`proxmoxer`).

## 1. Resource Pooling
The controller queries `proxmox.nodes('proxmox').status.get()` to inspect the underlying hypervisor's shared compute and memory pool before deploying workloads:
* **Observed Host Capacity:** 12 CPU Cores | 15.55 GB RAM

## 2. On-Demand Self-Service (Tenant Provisioning)
Using a lightweight Alpine Linux template (`alpine-3.24-default_20261105_amd64.tar.xz`), the controller provisions an isolated tenant container (`LXC 500`, `tenant-app-01`) with:
* **Compute:** 1 vCPU core, 512 MB RAM
* **Storage:** 4 GB dedicated volume on `local-lvm`
* **Networking:** Attached to `vmbr0` (DHCP) with the Proxmox firewall explicitly enabled (`firewall=1`)
* **Isolation:** Deployed as an **unprivileged** container (`unprivileged=1`)

## 3. Rapid Elasticity (Horizontal Scaling)
To demonstrate horizontal scale-out, the controller programmatically clones `LXC 500` into a second instance (`LXC 501`, `tenant-app-02`) and boots both containers.

> **Engineering Note:** Proxmox VE restricts full clones of actively running LXC containers unless cloned from a snapshot. To handle this cleanly in code, `LXC 500` is provisioned in a stopped state (`start=0`), cloned to `LXC 501` (`full=1`), and then both instances are started together.

## 4. Clean Teardown & Deprovisioning
**Cell 5** iterates through `[500, 501]`, stops both containers, and purges their storage volumes (`delete(purge=1)`) to prevent resource sprawl after testing.