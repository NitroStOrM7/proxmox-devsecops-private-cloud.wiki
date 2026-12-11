# Runtime Defense & Weaponization-Proof SOAR

## 1. Live Deep-Learning Autoencoder XAI-IDS (`OnlineAutoencoder-6-3-6`)

Instead of relying on static signatures or basic z-scores, `xai-ids-vneta.service` runs a pure-Python **online neural Autoencoder (`6 → 3 → 6` bottleneck)** directly on live `vnetA` traffic in 5-second sliding windows.

* **Features Extracted:** `pkt_count`, `byte_volume`, `unique_src_ips`, `unique_dst_ports`, `syn_ratio`, `avg_pkt_size`.
* **Concept-Drift Adaptation:** After a 15-second warm-up (`250` backpropagation epochs), the model updates weights online (`lr = 0.01`) **only on benign windows**. During an anomaly, weights freeze so an attacker cannot poison the baseline.
* **Reconstruction-Error XAI:** When Mean Squared Error (MSE) crosses the dynamic threshold, each feature's exact contribution is calculated as:
  $$\text{Contribution}_i = \frac{(x_i - \hat{x}_i)^2}{\sum_j (x_j - \hat{x}_j)^2}$$

---

## 2. Weaponization-Proof SOAR Responder

Automated remediation is a common self-DoS vector: an attacker who discovers automated snapshotting can spam port scans to exhaust hypervisor disk space. `soar-responder.service` prevents this with a **3-layer circuit breaker**:

1. **Cooldown Gate (`60s`):** Suppresses repeat triggers immediately after an action (`SUPPRESSED_COOLDOWN`).
2. **Hourly Trip Limit (`MAX_ACTIONS_PER_HOUR = 3`):** Trips the breaker to `OPEN` (alert-only mode) if exceeded, requiring manual operator reset.
3. **Snapshot Storage Cap (`MAX_SOAR_SNAPSHOTS = 3`):** Counts existing `soar-*` snapshots on `LXC 502` before creating a new one.

---

## 3. Live Verification Proof

A 60-port TCP scan against `LXC 502` triggered the full closed-loop pipeline in under 2 seconds:

* **Autoencoder Detection:** `mse: 0.110639`, `anomaly_score: 616.47` (threshold `30.0`).
* **Top XAI Drivers:** `unique_dst_ports` (`56.8%`, 124 observed), `syn_ratio` (`20.3%`, 0.44), `pkt_count` (`14.0%`, 140).
* **Automated Forensics:** `FORENSIC_RESPONSE_EXECUTED` created Proxmox snapshot `soar-20261211-223951` nested under `hardened-baseline`.
* **Circuit Breaker Test:** A repeat alert arriving 1.4 seconds after a snapshot was immediately blocked with `SUPPRESSED_COOLDOWN` (`cooldown_remaining_sec: 58.6`).

<!-- Upload your terminal screenshots of /var/log/xai-ids-alerts.jsonl, /var/log/soar-audit.jsonl, and `pct listsnapshot 502` below -->
![DL-XAI-IDS and SOAR Verification](images/soar-dl-xai-proof.png)