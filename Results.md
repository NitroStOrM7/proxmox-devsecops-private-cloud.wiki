# Demo Results & Screenshots

This page documents live verification across every layer of the Proxmox VE DevSecOps Private Cloud—from multi-tenant RBAC, shift-left Policy-as-Code gates, SLSA Level 3 provenance, and SPIFFE/SPIRE workload identity to live Deep-Learning XAI-IDS, weaponization-proof SOAR, eBPF kernel enforcement, OpenBao PKI, and continuous NIST 800-53 OSCAL 1.1.2 compliance.

---

## 1. Multi-Tenant Isolation & Scoped RBAC

Tenant A (`tenant-a@pve`) is restricted strictly to its assigned resource pool (`tenant-a`) and SDN network (`vnetA`, `10.10.1.0/24`), with zero visibility into the Proxmox host or other tenant workloads.

| Check | Expected Behavior | Verified Result |
| :--- | :--- | :--- |
| **Pool Scoping** | `tenant-a@pve` only sees Tenant A containers | Confirmed: only `LXC 500` and `LXC 502` visible |
| **Host Isolation** | No Proxmox node shell or cluster settings exposed | Confirmed: host-level controls blocked |
| **SDN Isolation** | Traffic isolated to `vnetA` (`10.10.1.0/24`) | Confirmed: L2 port-isolated Simple SDN zone active |

---

## 2. Automated Hardening & Forensic Incident Response

Ansible enforces baseline tenant firewall rules (`ANSIBLE-BLOCK-TENANT-B`), while the runtime drift monitor detects unauthorized firewall changes, captures a forensic snapshot, and neutralizes the drift automatically.

- **Firewall Remediation:** Unauthorized `DEMO-DRIFT-SSH` rule is automatically disabled while baseline isolation rules remain active.
- **Forensic Snapshotting:** `LXC 502` snapshots confirm both `hardened-baseline` and the automated `forensic-20261211-024647` capture.

---

## 3. Metrics-Driven Reactive Auto-Scaling

Under sustained load, the scaling controller dynamically adjusts container compute allocations without conflicting with declarative OpenTofu runs (`lifecycle { ignore_changes = [cpu, memory] }`).

- **Verified Result:** `LXC 502` scaled live to **2 vCPUs** and **1.00 GiB RAM** without causing OpenTofu state drift on subsequent CI/CD runs.

---

## 4. Shift-Left Policy-as-Code & CI/CD OSCAL Assessment Results

Every Pull Request and push to `main` runs through `.github/workflows/devsecops.yml` (`Gitleaks`, `tofu validate`, `ansible-lint`, and custom `Checkov` rules) before any deployment job can execute.

- **PR Policy Gate Blocking:** An intentional test Pull Request modifying `LXC 502` to `unprivileged = false` triggers `CKV_PROXMOX_1` (NIST SP 800-53 `AC-6`), failing `security-gates` and automatically skipping `deploy-and-harden`.
- **CI/CD Compliance Artifact:** Every run converts Checkov JSON output into a machine-readable **NIST OSCAL 1.1.2** `assessment-results` file (`oscal-assessment-results.json`) mapped to `AC-6` and `SC-7`, uploaded under **Actions → Artifacts** regardless of pass/fail status.

---

## 5. Supply-Chain Security (SLSA L3) & Workload Identity (SPIFFE/SPIRE)

### SLSA Build Level 3 Provenance
- **Verified Result:** On push to `main`, `security-gates` packages `terraform/`, `ansible/`, and `policies/` into `proxmox-iac-bundle.tar.gz` and delegates cryptographic signing to an isolated reusable workflow (`.github/workflows/slsa-attest.yml`) via `actions/attest-build-provenance@v2`.
- **Verification Command:**
  ```bash
  gh attestation verify proxmox-iac-bundle.tar.gz \
    --owner NitroStOrM7 \
    --signer-workflow NitroStOrM7/proxmox-devsecops-private-cloud/.github/workflows/slsa-attest.yml
  ```

### Cryptographic Workload Identity (SPIFFE / SPIRE)
`spire-server` (`v1.11.2`, trust domain `spiffe://proxmox.lab`) attests `LXC 502` over the private SDN gateway (`10.10.1.1:8081`) and mints short-lived, auto-rotating X.509 **SVIDs** with zero static secrets.

- **Verified Result:** `spire-agent` fetched a live X.509 SVID for **`spiffe://proxmox.lab/tenant-a/app`** in **1.72 ms** with a **1-hour TTL** backed by a **24-hour rotating CA**:

<img width="1060" height="165" alt="Screenshot 2026-12-11 154131" src="https://github.com/user-attachments/assets/f2231f7f-5928-4de3-b0cd-fad11dd4f353" />

---

## 6. Live Deep-Learning Autoencoder XAI-IDS (`OnlineAutoencoder-6-3-6`)

Upgraded from the initial statistical z-score sensor to a live streaming **6 → 3 → 6 Neural Autoencoder** (`xai-ids-vneta.service`) running on `vnetA` with online benign concept-drift adaptation (`lr = 0.01`, frozen on anomalies) and per-feature squared reconstruction-error XAI.

- **Simulated Attack:** 60-port TCP scan against `LXC 502` on `vnetA`.
- **Verified Result:** Flagged at `2026-12-11T22:39:50Z` with **`mse: 0.110639`** and **`anomaly_score: 616.47`** (threshold `30.0`), attributing the reconstruction error to:
  - **`unique_dst_ports`:** `56.8%` contribution (`124.0` observed)
  - **`syn_ratio`:** `20.3%` contribution (`0.44` observed)
  - **`pkt_count`:** `14.0%` contribution (`140.0` observed)
- **Closed-Loop Trigger:** Two seconds later (`22:39:52Z`), `soar-responder.service` executed `FORENSIC_RESPONSE_EXECUTED`, capturing `pct_snapshot:soar-20261211-223951` (`actions_this_hour: 2`).

<img width="2044" height="261" alt="Screenshot 2026-12-11 164004" src="https://github.com/user-attachments/assets/64b67224-95de-4a88-b8e4-10b819b84ae1" />


![Live Deep-Learning Autoencoder XAI-IDS and SOAR Response](images/dl-xai-ids-soar-proof.png)

---

## 7. Weaponization-Proof SOAR & 3-Layer Circuit Breaker

`soar-responder.service` tails `/var/log/xai-ids-alerts.jsonl` and enforces a 3-layer anti-weaponization circuit breaker (60s cooldown gate, 3 actions/hour trip to `OPEN`, and a hard cap of 3 automated snapshots) so attackers cannot spam scans to exhaust Proxmox storage.

- **Forensic Capture:** `FORENSIC_RESPONSE_EXECUTED` created `soar-20261211-222931` nested cleanly under `hardened-baseline` in `pct listsnapshot 502`.
- **Anti-Weaponization Proof:** A repeat high-score alert (`126.59`) arriving 1.4 seconds later was immediately blocked with **`SUPPRESSED_COOLDOWN`** (`cooldown_remaining_sec: 58.6`).

<img width="2036" height="196" alt="Screenshot 2026-12-11 163006" src="https://github.com/user-attachments/assets/9a098d25-0bd7-450b-9907-97b207cb4c2b" />


![SOAR Circuit Breaker and Proxmox Snapshot Tree](images/soar-circuit-breaker-proof.png)

---

## 8. eBPF Kernel-Level Runtime Enforcement (Cilium Tetragon)

Cilium Tetragon (`v1.8.0`) attaches eBPF kprobes directly to the Proxmox host kernel via BTF (`/sys/kernel/btf/vmlinux`) using `policies/tetragon/enforce-secret-block.yaml`.

- **Simulated Violation:** `pct exec 502 -- sh -c 'cat /tmp/ebpf-protected-secret || touch /tmp/ebpf-protected-secret'`
- **Verified Result:** Kernel intercepted `fd_install` and terminated the process immediately with **`SIGKILL`** (**`Exit code: 137`**) before userspace could create or read the file.

<img width="2047" height="436" alt="Screenshot 2026-12-11 163624" src="https://github.com/user-attachments/assets/52d74688-1c36-4bdd-9fac-e3ad7b91638a" />

![Cilium Tetragon eBPF SIGKILL Enforcement](images/tetragon-ebpf-sigkill-proof.png)

---

## 9. Zero-Trust Secrets & Internal PKI (OpenBao)

OpenBao (`v2.7.3`) runs with Raft storage, GitHub Actions OIDC/JWT authentication (`auth/jwt/role/github-actions`, `5m` TTL), and an internal `proxmox.lab` Root CA (`max_ttl: 24h`).

- **Verified Result:** `bao write pki/issue/proxmox-lab common_name="lxc-502.proxmox.lab" ttl="1h"` issued a live 2048-bit RSA X.509 certificate and CA chain on demand.

<img width="874" height="1013" alt="Screenshot 2026-12-11 163821" src="https://github.com/user-attachments/assets/81f64463-78d2-4d44-b910-6a012cb901b7" />


![OpenBao Internal PKI Certificate Issuance](images/openbao-pki-proof.png)

---

## 10. Continuous NIST 800-53 Rev. 5 OSCAL 1.1.2 Live SSP

`scripts/generate_live_oscal_ssp.py` queries live Proxmox container configs, `spire-server`, `xai-ids-vneta.service`, and `soar-responder.service` to generate `/var/log/proxmox-oscal-ssp.json`.

| Control ID | NIST 800-53 Control | Live Verification Evidence | Status |
| :--- | :--- | :--- | :--- |
| **`AC-6`** | Least Privilege | `LXC 502 unprivileged=True` (`pct config 502`) | `IMPLEMENTED` |
| **`SC-7`** | Boundary Protection | `LXC 502 isolated on SDN vnetA with firewall=True` | `IMPLEMENTED` |
| **`IA-3`** | Workload Identification & Auth | `SPIRE server=active; workload SVID spiffe://proxmox.lab/tenant-a/app registered=True` | `IMPLEMENTED` |
| **`SI-4`** | System Monitoring | `Explainable ML IDS (xai-ids-vneta.service) status=active` | `IMPLEMENTED` |
| **`IR-4`** | Incident Handling | `SOAR Responder (soar-responder.service) status=active; verified audit/circuit-breaker events logged` | `IMPLEMENTED` |

<img width="1484" height="202" alt="Screenshot 2026-12-11 163520" src="https://github.com/user-attachments/assets/63004e80-5560-4546-87ad-c72107e3ad82" />

![Live NIST 800-53 OSCAL 1.1.2 SSP Verification](images/oscal-ssp-proof.png)

---

## Engineering & Troubleshooting Notes

- **Checkov on Ubuntu Runners:** Installing Checkov globally via `pip` on `ubuntu-latest` triggers a `pyOpenSSL` / `cryptography` conflict (`AttributeError: module 'lib' has no attribute 'GEN_EMAIL'`). Isolating Checkov inside `/tmp/checkov-venv` resolves the conflict cleanly.
- **Persistent `spire-agent` in Minimal Alpine LXC:** Backgrounding `spire-agent` inside `pct exec 502 -- sh -c "... &"` terminates the child process as soon as `pct exec` exits. Running `nohup pct exec 502 -- /opt/spire/bin/spire-agent run -config /opt/spire/conf/agent.conf > /var/log/spire-agent-502.log 2>&1 &` from the Proxmox host keeps the Workload API socket (`/tmp/spire-agent/public/api.sock`) persistently alive.