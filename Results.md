# Demo Results & Screenshots

Verified terminal outputs from `PrivateCloudAdvanced.ipynb` alongside key troubleshooting notes.

---

## 1. Baseline Security Compliance Report (Cell 4)
```text
=== PRIVATE CLOUD SECURITY COMPLIANCE REPORT ===
| Security Control               | Status   | Details                                  |
|--------------------------------|----------|------------------------------------------|
| Firewall Exposure (LXC 500)    | FAIL     | 1 rule(s) allow 0.0.0.0/0                |
| IAM Token Privilege Separation | FAIL     | Unrestricted tokens: root@pam!prometheus |
| Workload Isolation (LXC 500)   | PASS     | Container is unprivileged                |

[REMEDIATION] Disabling overly permissive 0.0.0.0/0 firewall rules...
 -> Disabled rule at position 0 (Comment: DEMO-INSECURE-SSH)
[REMEDIATION] Complete. Re-run audit to confirm PASS.
```

---

## 2. Multi-Tenant SDN & RBAC Deployment (Cells 6–7)
```text
Creating SDN Simple Zone 'tenantz'...
Configuring VNet 'vnetA' & Subnet 10.10.1.0/24...
Configuring VNet 'vnetB' & Subnet 10.10.2.0/24...
Applying SDN configuration...
Provisioning tenant-a-app (LXC 500) into tenant-a on vnetA...
Provisioning tenant-b-app (LXC 501) into tenant-b on vnetB...
Firewall isolation applied on LXC 500 (blocking 10.10.2.0/24).
Firewall isolation applied on LXC 501 (blocking 10.10.1.0/24).
Created user: tenant-a@pve | Bound tenant-a@pve -> /pool/tenant-a (Role: PVEVMUser)
Created user: tenant-b@pve | Bound tenant-b@pve -> /pool/tenant-b (Role: PVEVMUser)
```

---

## 3. Declarative OpenTofu & Ansible Hardening (Cells 8–9)
```text
proxmox_virtual_environment_container.tenant_iac_01: Creation complete after 5s [id=502]
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

PLAY [Post-Provisioning Hardening for OpenTofu Tenant (LXC 502)] ***************
localhost : ok=4    changed=4    unreachable=0    failed=0
```

---

## 4. Forensic Incident Response & Auto-Scaling (Cells 10–11)
```text
[ALERT] Detected 1 non-compliant rule(s) on LXC 502!
[FORENSICS] Capturing pre-remediation snapshot 'forensic-20261211-024647'...
 -> Snapshot 'forensic-20261211-024647' captured.
[REMEDIATION] Disabled rule at pos 0 (DEMO-DRIFT-SSH).

[Poll 3/3] CPU: 86.4% (SIMULATED SPIKE) | RAM: 0.28% (1 vCPU, 512 MB)
[AUTOSCALE] Threshold breached! Scaling LXC 502 live:
 -> vCPU: 1 -> 2 | RAM: 512 MB -> 1024 MB
[VERIFIED] LXC 502 now running with 2 vCPU and 1024 MB RAM.
```

---

## 5. Master Teardown & OpenTofu Drift Observation (Cell 12)
During `tofu destroy`, OpenTofu refreshed state and automatically detected the out-of-band vertical scale-up (`cores = 2`, `dedicated = 1024`) before cleanly destroying `LXC 502` in **6 seconds**, followed by full removal of `LXC 500`/`501`, RBAC users, resource pools, and the `tenantz` SDN stack.

---

## Troubleshooting & Lessons Learned
* **`pip` + `socks5h://` Proxy Bug:** Installing Ansible failed under `HTTPS_PROXY=socks5h://localhost:1055` due to a `urllib3` `PoolKey` conflict. Fixed by clearing proxy env vars inline for `pip` only (`HTTP_PROXY= HTTPS_PROXY= pip install -q ansible`).
* **Proxmox Login Realm:** Tenant logins (`tenant-a`) require switching the Proxmox Web UI **Realm** dropdown from `Linux PAM` to `Proxmox VE authentication server` (`pve`) and setting a password via `proxmox.access.password.put()`.
* **IaC vs. Auto-Scaling Drift:** In production, add `lifecycle { ignore_changes = [cpu, memory] }` to OpenTofu container resources so reactive auto-scaling does not conflict with declarative CI/CD plans.

---

## CI/CD Policy Gate & OSCAL Compliance Proof

* **Shift-Left PR Blocking:** The open demo Pull Request in this repository modifies `LXC 502` to `unprivileged = false`, triggering `CKV_PROXMOX_1` to fail the `security-gates` job and automatically skip `deploy-and-harden`.
* **OSCAL Compliance Artifact:** Every completed GitHub Actions run attaches a downloadable `oscal-assessment-results` artifact containing `oscal-assessment-results.json` mapped to NIST SP 800-53 (`AC-6`, `SC-7`).
* **Troubleshooting Note (Checkov on Ubuntu Runners):** Installing Checkov globally via `pip` on `ubuntu-latest` causes a `pyOpenSSL` / `cryptography` conflict (`AttributeError: module 'lib' has no attribute 'GEN_EMAIL'`). Isolating Checkov in `/tmp/checkov-venv` resolves this cleanly.