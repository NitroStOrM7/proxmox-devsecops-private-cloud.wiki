# Zero-Hallucination, Workload-Aware XAI-to-eBPF Containment (v3)

Traditional runtime security forces a trade-off between **static eBPF policies** (which cannot adapt to novel traffic anomalies) and **LLM-generated policies** (which risk syntax errors, hallucinated selectors, and production outages). Version 3 eliminates both failure modes by deterministically compiling mathematical XAI feature attributions directly into kernel-enforced **Cilium Tetragon** `TracingPolicies`.

---

## 1. Anti-Poisoning Online Autoencoder (`scripts/dl_xai_ids.py`)

`OnlineAutoencoder-6-3-6` captures live traffic on `vnetA` in 5-second windows, trains for 250 epochs on baseline traffic, and computes per-feature Mean Squared Error (MSE) contributions for every anomaly.

To prevent adversarial **low-and-slow model poisoning** (where an attacker gradually shifts the baseline until scans look benign), v3 enforces two mathematical guards:
* **Safe-Margin Training Gate (`score < 12.0`):** Online concept-drift adaptation (`lr = 0.01`) is strictly frozen for any window scoring in the `12.0–30.0` gray zone (0.4× the `30.0` alert threshold).
* **Golden-Baseline Weight Clamp (`±0.15`):** Immediately after the 250-epoch warm-up, `W1`, `b1`, `W2`, and `b2` are snapshotted. Every subsequent online weight update is hard-clamped within `±0.15` of the golden baseline so gradual drift can never blind the detector.

---

## 2. Deterministic Policy Synthesis (`scripts/xai_ebpf_synthesizer.py`)

When `dl_xai_ids.py` emits an alert with `anomaly_score >= 50.0` and recon XAI attribution (`unique_dst_ports + syn_ratio >= 50.0%`), the synthesizer executes a deterministic, zero-LLM compilation pipeline solving five production gaps:

1. **Tenant-Scoped Blast Radius:** Queries `lxc-info -n 502 -p -H` and reads `/proc/<pid>/ns/net` to inject the container's live NetNS inode into `matchNamespaces`.
2. **VFS/Symlink Evasion Resistance:** Hooks the kernel `tcp_connect` socket kprobe (`type: sock`) instead of fragile file paths.
3. **Workload-Aware Safety:** Uses `matchBinaries` with `operator: NotIn` to exempt `/opt/spire/bin/spire-agent`, ensuring mTLS identity rotation continues uninterrupted during active containment.
4. **Dynamic CIDR Scoping:** Uses `matchArgs` (`operator: DAddr`) to scope `SIGKILL` enforcement strictly to the active SDN subnet (`10.10.1.0/24`).
5. **Anti-Self-DoS & Auto-Recovery:** Enforces a 60-second cooldown gate (`COOLDOWN_SEC`), hot-loads via `tetra tracingpolicy add`, and automatically unloads via `tetra tracingpolicy delete` after 45 seconds (`POLICY_TTL_SEC`).

### Synthesized Kernel Policy Example
```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "xai-v3-contain-ct502"
spec:
  kprobes:
  - call: "tcp_connect"
    syscall: false
    args:
    - index: 0
      type: "sock"
    selectors:
    - matchNamespaces:
      - namespace: Net
        operator: In
        values:
        - "4026532775"
      matchBinaries:
      - operator: "NotIn"
        values:
        - "/opt/spire/bin/spire-agent"
      matchArgs:
      - index: 0
        operator: "DAddr"
        values:
        - "10.10.1.0/24"
      matchActions:
      - action: Sigkill
```