# Architecture & Zero-Trust Setup

## Zero-Trust Connectivity (No Exposed Ports)
Exposing the Proxmox VE management interface (`:8006`) directly to the public internet introduces unnecessary attack surface. Instead, this project uses **Tailscale in Userspace Networking Mode** inside Google Colab to establish an encrypted WireGuard tunnel to the local Proxmox host.

Because Colab containers do not provide kernel-level `/dev/net/tun` interfaces, `tailscaled` runs in userspace mode and exposes a local SOCKS5 proxy (`localhost:1055`). All `proxmoxer` API calls are routed through that proxy via `HTTPS_PROXY=socks5h://localhost:1055`.

## Credential & Secrets Management
No API keys, passwords, or Tailscale auth keys are hardcoded in the notebook. All sensitive values are stored in **Google Colab Secrets** and injected at runtime via `google.colab.userdata`:

| Colab Secret | Purpose |
| :--- | :--- |
| `TS_AUTHKEY` | Reusable, **ephemeral** Tailscale Auth Key (auto-removes Colab nodes when the session ends) |
| `PVE_HOST` | Private Tailscale IP (`100.x.y.z`) of the Proxmox VE host |
| `PVE_NODE` | Proxmox node name (`proxmox`) |
| `PVE_TOKEN_NAME` | Proxmox API Token ID |
| `PVE_TOKEN_SECRET` | Proxmox API Token UUID secret |

## Connection Verification
1. **Cell 1** installs `proxmoxer`, `requests[socks]`, `tabulate`, and Tailscale, then starts the userspace daemon and joins the Tailnet.
2. **Cell 2** authenticates to the Proxmox REST API over the SOCKS5 proxy and queries `/version` to confirm connectivity to node `proxmox`.