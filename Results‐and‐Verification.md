# Live Verification & Results

## 1. 5-Stage Workload-Aware XAI-to-eBPF Containment Proof (v3)

After the 250-epoch Autoencoder warm-up, a 60-port TCP scan was fired against `LXC 502` on `vnetA` to verify end-to-end neural detection, kernel containment, workload exemption, host isolation, and automatic TTL rollback:

| Test Stage | Target / Binary | Expected | Observed | Status |
| :--- | :--- | :---: | :---: | :---: |
| **1. Pre-Attack Baseline** | `LXC 502` → `nc` to `10.10.1.1:8081` | `0` | `0` | Passed |
| **2. Neural XAI Trigger** | `OnlineAutoencoder-6-3-6` (`vnetA`) | Score ≥ 50.0 | `1066.11` (`75.2%` recon XAI: `unique_dst_ports 54.6%`, `syn_ratio 20.6%`) | Triggered (`03:35:41Z`) |
| **3. Unauthorized Tenant Traffic** | `LXC 502` → `nc` to `10.10.1.1:8081` | `137` (`SIGKILL`) | `137` | **Killed in kernel space** |
| **4. Protected mTLS Workload** | `LXC 502` → `/opt/spire/bin/spire-agent` | `0` | `0` | **Survived containment** |
| **5. Host Blast Radius** | Proxmox Host → `127.0.0.1:8200` | `0` | `0` | **Zero host impact** |
| **6. Automatic TTL Rollback (45s)** | `LXC 502` → `nc` after `03:36:25Z` unload | `0` | `0` | **Auto-recovered** |

### Live Audit Trail (`/var/log/xai-ebpf-synth.jsonl`)
```json
{"timestamp": "2026-12-12T03:35:41Z", "event": "EBPF_V3_WORKLOAD_AWARE_CONTAINMENT_LOADED", "policy_name": "xai-v3-contain-ct502", "target_ct": "502", "netns_inode": "4026532775", "scoped_cidr": "10.10.1.0/24", "exempt_binaries": ["/opt/spire/bin/spire-agent"], "kernel_hook": "tcp_connect", "attack_class": "RECON_PORT_SCAN", "anomaly_score": 1066.11, "xai_justification": {"recon_xai_pct": 75.2, "features": {"unique_dst_ports": 54.6, "syn_ratio": 20.6, "avg_pkt_size": 12.6}}, "load_method": "tetra_hotload", "ttl_sec": 45, "expires_at_utc": "2026-12-12T03:36:25Z"}
{"timestamp": "2026-12-12T03:36:25Z", "event": "EBPF_POLICY_EXPIRED_ROLLBACK", "policy_name": "xai-v3-contain-ct502", "target_ct": "502", "netns_inode": "4026532775", "scoped_cidr": "10.10.1.0/24", "ttl_sec": 45, "unload_method": "tetra_hotunload"}
```

---

## 2. Supporting Security Control Verifications
* **Static eBPF File Protection (`fd_install`):** Unauthorized read of `/tmp/ebpf-protected-secret` inside `LXC 502` terminated immediately by kernel `SIGKILL` (`Exit code: 137`).
* **SOAR Circuit Breaker:** High-confidence alerts trigger automated Proxmox forensic snapshots (`pct_snapshot:soar-...`), while repeat floods are blocked with `SUPPRESSED_COOLDOWN` (60s cooldown, 3 actions/hour cap, max 3 snapshots).
* **OpenBao Internal PKI:** Live 1-hour X.509 certificates issued on demand via `bao write pki/issue/proxmox-lab common_name="lxc-502.proxmox.lab" ttl="1h"`.
* **OSCAL 1.1.2 Compliance:** `generate_live_oscal_ssp.py` verified all 5 core controls (`AC-6`, `SC-7`, `IA-3`, `SI-4`, `IR-4`) as `IMPLEMENTED` in `/var/log/proxmox-oscal-ssp.json`.

---

## 3. Known Limitations & Future Work
* **Multi-Node Topology Correlation:** `TARGET_CT` and `INTERFACE_CIDR_MAP` are scoped to a single-node Proxmox lab; hyperscale clusters require dynamic IP-to-cgroup/NetNS correlation across overlays and NAT.
* **Template Parameterization vs. Arbitrary Synthesis:** Deterministic synthesis currently parameterizes pre-vetted `tcp_connect` templates for recon anomalies rather than synthesizing arbitrary policies for non-TCP or memory-only exploits.
* **Allowlist Evasion & Benchmarking:** Exempting `spire-agent` assumes the allowlisted binary is uncompromised; formal false-positive and adversarial poisoning resistance require evaluation across full enterprise packet captures.