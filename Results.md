# Demo Results & Screenshots

This page documents live verification across every layer of the Proxmox VE DevSecOps Private Cloud—from multi-tenant RBAC and automated forensic incident response to shift-left Policy-as-Code gates, SLSA Level 3 provenance, and cryptographic workload identity.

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

* **Firewall Remediation:** Unauthorized `DEMO-DRIFT-SSH` rule is automatically disabled while baseline isolation rules remain active.
* **Forensic Snapshotting:** `LXC 502` snapshots confirm both `hardened-baseline` and the automated `forensic-20261211-024647` capture.

---

## 3. Metrics-Driven Reactive Auto-Scaling

Under sustained load, the scaling controller dynamically adjusts container compute allocations without conflicting with declarative OpenTofu runs (`lifecycle { ignore_changes = [cpu, memory] }`).

* **Verified Result:** `LXC 502` scaled live to **2 vCPUs** and **1.00 GiB RAM** without causing OpenTofu state drift on subsequent CI/CD runs.

---

## 4. Shift-Left Policy-as-Code & NIST OSCAL 1.1.2 Compliance

Every Pull Request and push to `main` runs through `.github/workflows/devsecops.yml` (`Gitleaks`, `tofu validate`, `ansible-lint`, and custom `Checkov` rules) before any deployment job can execute.

* **PR Policy Gate Blocking:** An intentional test Pull Request modifying `LXC 502` to `unprivileged = false` triggers `CKV_PROXMOX_1` (NIST SP 800-53 `AC-6`), failing `security-gates` and automatically skipping `deploy-and-harden`.
* **Continuous Compliance Artifact:** Every run converts Checkov JSON output into a machine-readable **NIST OSCAL 1.1.2** `assessment-results` file (`oscal-assessment-results.json`) mapped to `AC-6` and `SC-7`, uploaded under **Actions → Artifacts** regardless of pass/fail status.

---

## 5. Supply-Chain Security (SLSA L3) & Workload Identity (SPIFFE/SPIRE)

### SLSA Build Level 3 Provenance
* **Verified Result:** On push to `main`, `security-gates` packages `terraform/`, `ansible/`, and `policies/` into `proxmox-iac-bundle.tar.gz` and delegates cryptographic signing to an isolated reusable workflow (`.github/workflows/slsa-attest.yml`) via `actions/attest-build-provenance@v2`.
* **Verification Command:**
  ```bash
  gh attestation verify proxmox-iac-bundle.tar.gz \
    --owner <your-github-username> \
    --signer-workflow <your-github-username>/<your-repo>/.github/workflows/slsa-attest.yml
  ```

### Cryptographic Workload Identity (SPIFFE / SPIRE)
`spire-server` (`v1.11.2`, trust domain `spiffe://proxmox.lab`) attests `LXC 502` over the private SDN gateway (`10.10.1.1:8081`) and mints short-lived, auto-rotating X.509 **SVIDs** with zero static secrets.

* **Verified Result:** `spire-agent` fetched a live X.509 SVID for **`spiffe://proxmox.lab/tenant-a/app`** in **1.72 ms** with a **1-hour TTL** backed by a **24-hour rotating CA**:

<img width="1060" height="165" alt="Screenshot 2026-12-11 154131" src="https://github.com/user-attachments/assets/f2231f7f-5928-4de3-b0cd-fad11dd4f353" />


---

## Engineering & Troubleshooting Notes

* **Checkov on Ubuntu Runners:** Installing Checkov globally via `pip` on `ubuntu-latest` triggers a `pyOpenSSL` / `cryptography` conflict (`AttributeError: module 'lib' has no attribute 'GEN_EMAIL'`). Isolating Checkov inside `/tmp/checkov-venv` resolves the conflict cleanly.
* **Persistent `spire-agent` in Minimal Alpine LXC:** Backgrounding `spire-agent` inside `pct exec 502 -- sh -c "... &"` terminates the child process as soon as `pct exec` exits. Running `nohup pct exec 502 -- /opt/spire/bin/spire-agent run -config /opt/spire/conf/agent.conf > /var/log/spire-agent-502.log 2>&1 &` from the Proxmox host keeps the Workload API socket (`/tmp/spire-agent/public/api.sock`) persistently alive.

---

## 6. Explainable ML Intrusion Detection (XAI-IDS) on `vnetA`

A persistent `systemd` sensor (`xai-ids-vneta.service`) monitors the `vnetA` SDN bridge and logs structured JSONL alerts (`/var/log/xai-ids-alerts.jsonl`) with feature-level explanations whenever traffic deviates from its learned baseline.

* **Simulated Attack:** 60-port TCP scan against `LXC 502` on `vnetA`.
* **Verified Result:** Detected with **`anomaly_score: 293.76`** (124 unique destination ports, 136 packets, 8,704 bytes), attributing the alert to:
  * **`byte_vol`:** `50.9%` contribution
  * **`unique_dst_ports`:** `25.2%` contribution
  * **`pkt_count`:** `24.0%` contribution

<img width="1037" height="909" alt="Screenshot 2026-12-11 155810" src="https://github.com/user-attachments/assets/b9a78ee8-2148-4a1c-8d3b-91a750771828" />

