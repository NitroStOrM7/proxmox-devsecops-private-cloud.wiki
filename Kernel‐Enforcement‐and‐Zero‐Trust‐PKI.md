# Kernel Enforcement (eBPF) & Zero-Trust PKI

## 1. Cilium Tetragon eBPF Runtime Enforcement

Network-layer monitoring cannot stop post-exploitation file access or container escapes inside a compromised tenant. **Cilium Tetragon (`v1.8.0`)** attaches eBPF kprobes directly to the Proxmox host kernel (using kernel BTF at `/sys/kernel/btf/vmlinux`) to enforce policies in kernel space before userspace syscalls complete.

* **Active Policy (`policies/tetragon/enforce-secret-block.yaml`):** Hooks `fd_install` and sends an immediate **`SIGKILL`** to any process attempting to open `/tmp/ebpf-protected-secret`.
* **Live Verification:** Executing `pct exec 502 -- sh -c 'cat /tmp/ebpf-protected-secret || touch /tmp/ebpf-protected-secret'` returned **`Exit code: 137`** (`128 + 9`), proving the kernel terminated the process before the file could be created or read.

<!-- Upload your Tetragon Exit code 137 screenshot below -->
![Tetragon eBPF SIGKILL Proof](images/tetragon-sigkill-proof.png)

---

## 2. OpenBao Secrets Engine & Internal PKI (`proxmox.lab`)

To eliminate static credentials across CI/CD and internal services, **OpenBao (`v2.7.3`)** runs with Raft storage and two core engines:

* **GitHub Actions OIDC/JWT Auth (`auth/jwt/role/github-actions`):** Cryptographically validates short-lived GitHub OIDC tokens bound strictly to `repository: NitroStOrM7/proxmox-devsecops-private-cloud` with a `5m` TTL.
* **Internal PKI Root CA (`pki/roles/proxmox-lab`):** Issues short-lived X.509 certificates (`1h`–`24h` TTL) for `*.proxmox.lab` workloads.
* **Live Verification:** `bao write pki/issue/proxmox-lab common_name="lxc-502.proxmox.lab" ttl="1h"` issued a signed 1-hour leaf certificate and CA chain on demand.

<!-- Upload your OpenBao PKI certificate issuance screenshot below -->
![OpenBao PKI Proof](images/openbao-pki-proof.png)