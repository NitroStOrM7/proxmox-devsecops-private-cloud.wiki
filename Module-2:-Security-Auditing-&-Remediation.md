# Module 2: Private Cloud Security & Misconfiguration Scanner

This module programmatically audits the live Proxmox VE environment for common private cloud misconfigurations, outputs a **Pass/Fail** compliance table, and automatically remediates network exposure via API.

## Security Controls Audited

| Security Control | Audit Method | Risk Addressed |
| :--- | :--- | :--- |
| **Firewall Exposure** | Queries `lxc(500).firewall.rules.get()` for active `ACCEPT` rules with source `0.0.0.0/0` or unspecified | Unrestricted inbound network exposure (e.g., open SSH on TCP/22) |
| **IAM Token Privilege Separation** | Queries `access.users.get(full=1)` and checks `privsep` on all API tokens | Over-privileged automation tokens inheriting full `root@pam` permissions |
| **Workload Isolation** | Queries `lxc(500).config.get()` and verifies `unprivileged == 1` | Container escape risk from privileged root mapping to the host |

## Automated Remediation Workflow
1. **Misconfiguration Injection (Demo):** For repeatable testing, Cell 4 injects an inbound `ACCEPT` rule on `LXC 500` allowing TCP port `22` from `0.0.0.0/0` (`DEMO-INSECURE-SSH`).
2. **Detection:** The scanner flags the rule as `FAIL` in the compliance report.
3. **API Remediation:** The script loops through all flagged rules and sends `PUT .../firewall/rules/{pos}` with `enable=0`, immediately disabling the insecure rule without manual intervention.