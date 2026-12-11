# Module 2: Security Auditing & Remediation

This module implements continuous security posture auditing, automated post-provisioning hardening, and a forensic-first incident response loop.

---

## 1. Baseline Security & Misconfiguration Scanner (Cell 4)
Audits the Proxmox environment across three controls and renders a compliance report via `tabulate`:
1. **Firewall Exposure:** Injects a test `0.0.0.0/0` SSH rule (`DEMO-INSECURE-SSH`) on `LXC 500`, flags it as `FAIL`, and automatically disables it (`enable=0`).
2. **IAM Token Privilege Separation:** Scans all Proxmox users and API tokens for `privsep=0` (successfully flagged `root@pam!prometheus`).
3. **Workload Isolation:** Verifies containers are running in unprivileged mode (`unprivileged=1`).

---

## 2. Cross-Tenant Isolation & Ansible Hardening (Cells 7 & 9)
* **L3 Cross-Tenant Firewall (Cell 7):** Enables container firewalls on `LXC 500` and `LXC 501` and injects explicit `IN` and `OUT` `DROP` rules blocking all traffic between `10.10.1.0/24` and `10.10.2.0/24`.
* **API-Driven Ansible Playbook (Cell 9):** Runs `proxmox-iac/harden_tenant.yml` (`connection: local` over SOCKS5) against `LXC 502` to enforce:
  1. Container firewall enabled with **Default-Deny Inbound** (`policy_in=DROP`, `policy_out=ACCEPT`).
  2. Inbound and outbound `DROP` rules blocking `tenant-b` (`10.10.2.0/24`).
  3. A clean `hardened-baseline` snapshot immediately after hardening.

---

## 3. Track 3: Forensic Incident Response & Alerting (Cell 10)
Upgrades the scanner into an automated IR loop on `LXC 502`:
1. **Detect Drift:** Injects and detects an unauthorized `0.0.0.0/0` SSH rule (`DEMO-DRIFT-SSH`).
2. **Preserve Forensic State First:** Captures a timestamped snapshot (`forensic-YYYYMMDD-HHMMSS`) *before* modifying container configuration so evidence is preserved.
3. **Remediate Without Destroying Audit Trail:** Disables the rule (`enable=0`) rather than deleting it.
4. **Compliance Alerting:** Formats an incident summary and dispatches it to Discord/Slack if `WEBHOOK_URL` is configured (bypassing the Tailscale SOCKS5 proxy for external HTTPS delivery).