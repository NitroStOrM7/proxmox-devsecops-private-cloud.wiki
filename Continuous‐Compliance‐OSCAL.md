# Continuous Compliance (NIST 800-53 Rev. 5 OSCAL 1.1.2)

Static compliance spreadsheets drift out of date the moment infrastructure changes. `scripts/generate_live_oscal_ssp.py` replaces manual documentation with a **live OSCAL 1.1.2 System Security Plan (SSP)** generator that queries running Proxmox, SPIRE, XAI-IDS, and SOAR services in real time and writes machine-readable JSON to `/var/log/proxmox-oscal-ssp.json`.

## Live Control Verification Matrix

| Control ID | NIST 800-53 Control | Live Verification Source | Verified Status |
| :--- | :--- | :--- | :--- |
| **`AC-6`** | Least Privilege | `pct config 502` (`unprivileged: 1`) | `IMPLEMENTED` |
| **`SC-7`** | Boundary Protection | `pct config 502` (`bridge=vnetA`, `firewall=1`) | `IMPLEMENTED` |
| **`IA-3`** | Workload Identification & Auth | `spire-server.service` active + `spiffe://proxmox.lab/tenant-a/app` registered | `IMPLEMENTED` |
| **`SI-4`** | System Monitoring | `xai-ids-vneta.service` (`OnlineAutoencoder-6-3-6`) active | `IMPLEMENTED` |
| **`IR-4`** | Incident Handling | `soar-responder.service` active + verified audit/circuit-breaker events in `/var/log/soar-audit.jsonl` | `IMPLEMENTED` |

<!-- Upload your generate_live_oscal_ssp.py terminal output screenshot below -->
![Live OSCAL 1.1.2 SSP Output](images/oscal-ssp-proof.png)