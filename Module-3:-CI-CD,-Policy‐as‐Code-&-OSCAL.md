# Module 3: CI/CD, Policy-as-Code & OSCAL

This module documents the automated **GitHub Actions DevSecOps pipeline** (`.github/workflows/devsecops.yml`), which shifts infrastructure security left, enforces custom Proxmox Policy-as-Code rules on every Pull Request, maintains persistent remote state in **Neon PostgreSQL**, and exports machine-readable **NIST OSCAL 1.1.2** compliance artifacts on every run.

---

## Pipeline Architecture

The workflow is split into two dependent jobs so that untrusted Pull Requests are fully scanned and audited without ever accessing deployment credentials or touching the Proxmox host:

```text
PR / Push to main
       │
       ▼
Job 1: security-gates (Runs on PR & Push)
 ├── Gitleaks Secret Scan
 ├── OpenTofu fmt -check & validate
 ├── Ansible Lint (ansible/harden_tenant.yml)
 ├── Checkov Policy-as-Code (CKV_PROXMOX_1, CKV_PROXMOX_2)
 └── NIST OSCAL 1.1.2 Conversion & Artifact Upload (if: always())
       │
       ▼ (main branch only, after all gates pass)
Job 2: deploy-and-harden (Runs on Push to main / workflow_dispatch)
 ├── Tailscale Ephemeral VPN Tunnel (tailscale/github-action@v3)
 ├── OpenTofu Init (Neon Postgres pg backend) & Apply
 └── Ansible Post-Deployment Hardening (Proxmox API)
```

---

## Shift-Left Security Gates (`security-gates`)

1. **Secret Scanning (`Gitleaks`):** Scans repository history (`fetch-depth: 0`) to block hardcoded API tokens, keys, or connection strings.
2. **IaC Hygiene (`OpenTofu`):** Runs `tofu fmt -check`, `tofu init -backend=false`, and `tofu validate` inside `terraform/`.
3. **Playbook Linting (`ansible-lint`):** Validates `ansible/harden_tenant.yml` for syntax and best practices.
4. **Custom Policy-as-Code (`Checkov`):** Runs inside an isolated Python virtual environment (`/tmp/checkov-venv`) to prevent Ubuntu runner `pyOpenSSL` dependency conflicts, evaluating `terraform/` against custom YAML rules in `policies/`.

### Custom Checkov Policies & NIST SP 800-53 Mapping

| Checkov ID | Policy File | Enforced Requirement | NIST SP 800-53 Control |
| :--- | :--- | :--- | :--- |
| `CKV_PROXMOX_1` | `policies/proxmox_unprivileged.yaml` | `unprivileged = true` on `proxmox_virtual_environment_container` | **AC-6** (Least Privilege) |
| `CKV_PROXMOX_2` | `policies/proxmox_firewall.yaml` | `firewall = true` on LXC network interfaces | **SC-7** (Boundary Protection) |

---

## Continuous Compliance-as-Code (NIST OSCAL 1.1.2)

Instead of relying on static compliance spreadsheets, the pipeline executes `scripts/checkov_to_oscal.py` immediately after Checkov finishes:

* **Captures Pass & Fail States:** The workflow captures Checkov's exit code (`set +e`), runs the OSCAL converter against `results_json.json`, and then exits with Checkov's original status code so failing PRs are still blocked.
* **Structured Output:** Generates a **NIST OSCAL 1.1.2 `assessment-results`** JSON file (`oscal-assessment-results.json`) containing run UUIDs, UTC timestamps, commit SHA, observations, and control findings (`satisfied` / `not-satisfied`).
* **Automated Evidence Retention:** Uses `actions/upload-artifact@v4` with `if: always()` so auditors can download the `oscal-assessment-results` zip from the **Artifacts** section of any pipeline run.

---

## Stateful Deployment & Hardening (`deploy-and-harden`)

* **Zero-Exposure Networking:** Connects the ephemeral GitHub Actions runner to the private Tailnet via `tailscale/github-action@v3` without exposing Proxmox port `8006` to the public internet.
* **Remote State & Locking:** Initializes OpenTofu against the **Neon PostgreSQL** `pg` backend (`TF_STATE_PG_CONN_STR`), ensuring idempotent runs (`No changes. Your infrastructure matches the configuration.`) and preventing concurrent state corruption.
* **Post-Provisioning Hardening:** Executes `ansible-playbook ansible/harden_tenant.yml` directly against the Proxmox API to enforce tenant-level firewall baselines on `LXC 502`.

---

## Required GitHub Repository Secrets

| Secret | Purpose |
| :--- | :--- |
| `PVE_HOST` | Tailscale IP or hostname of the Proxmox VE node |
| `PVE_NODE` | Proxmox node name (e.g., `pve`) |
| `PVE_TOKEN_NAME` | Proxmox API token ID under `root@pam` |
| `PVE_TOKEN_SECRET` | Proxmox API token secret |
| `TS_AUTHKEY` | Tailscale auth key for ephemeral CI runners |
| `TF_STATE_PG_CONN_STR` | Neon PostgreSQL connection URI for OpenTofu remote state |