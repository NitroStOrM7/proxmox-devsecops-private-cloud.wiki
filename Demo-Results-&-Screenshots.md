# Demo Results & Screenshots

## 1. Security Compliance Report & Automated Remediation (Google Colab)
Running **Cell 4** against `LXC 500` detected the injected `0.0.0.0/0` SSH firewall rule (`FAIL`), identified an unrestricted API token (`root@pam!prometheus`) missing privilege separation (`FAIL`), verified unprivileged container isolation (`PASS`), and automatically disabled the insecure firewall rule at position `0`.

<img width="419" height="122" alt="Screenshot 2026-12-10 195413" src="https://github.com/user-attachments/assets/69f85a04-ee17-4cb5-bd7b-d5992ae5a7f3" />



---

## 2. Remediated Firewall Rules Verified in Proxmox VE
Checking **500 (tenant-app-01) → Firewall** in the Proxmox VE web UI confirms that the `DEMO-INSECURE-SSH` rules (`0.0.0.0/0` on TCP port `22`) were programmatically disabled by the Colab controller (**On** checkboxes unchecked).

<img width="656" height="76" alt="Screenshot 2026-12-10 195615" src="https://github.com/user-attachments/assets/629dce39-3948-472c-825b-ea1dc9e2d9ce" />


---

## Key Takeaways
* **Zero-Trust Management:** Full lifecycle automation and security auditing were executed remotely from Google Colab with zero public ports opened on the local network.
* **Real-World Finding:** Beyond the simulated SSH misconfiguration, the scanner successfully caught a real IAM weakness (`root@pam!prometheus` lacking `privsep`), demonstrating practical value in a live private cloud.