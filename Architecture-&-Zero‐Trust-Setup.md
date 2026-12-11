# Architecture & Zero-Trust Setup

## Zero-Trust Connectivity (No Exposed Ports)

Proxmox VE management (`:8006`) is never exposed to the public internet. Because Google Colab runs in an ephemeral container without kernel `/dev/net/tun` privileges, **Tailscale** is launched in userspace networking mode with a local SOCKS5 proxy:

```bash
tailscaled --tun=userspace-networking --socks5-server=localhost:1055
tailscale up --authkey=<TS_AUTHKEY> --hostname=colab-cloud-controller
```

Setting `HTTP_PROXY` and `HTTPS_PROXY` to `socks5h://localhost:1055` routes `proxmoxer`, `curl`, and **OpenTofu** securely over the private Tailnet.

```text
Google Colab Controller (Python + OpenTofu + Ansible)
        │
        │  Tailscale Userspace Tunnel (socks5h://localhost:1055)
        ▼
Proxmox VE 9.2.10 Node (12 vCPU / 15.55 GB RAM / local-lvm)
  ├── SDN Simple Zone: tenantz
  │     ├── vnetA (10.10.1.0/24, isolate-ports=1, SNAT)
  │     │     ├── LXC 500 (tenant-a-app)   [Pool: tenant-a | Python API]
  │     │     └── LXC 502 (tenant-iac-01)  [Pool: tenant-a | OpenTofu + Ansible]
  │     └── vnetB (10.10.2.0/24, isolate-ports=1, SNAT)
  │           └── LXC 501 (tenant-b-app)   [Pool: tenant-b | Python API]
  ├── Cross-Tenant Firewall: Bidirectional DROP (10.10.1.0/24 <-> 10.10.2.0/24)
  └── Scoped RBAC: tenant-a@pve -> /pool/tenant-a | tenant-b@pve -> /pool/tenant-b
```

---

## Credential & Secrets Management

Zero credentials are hardcoded in the notebook or generated `.tf`/`.yml` files. All sensitive values are loaded at runtime via **Google Colab Secrets** (`google.colab.userdata`):

| Secret Name | Purpose |
| :--- | :--- |
| `TS_AUTHKEY` | Tailscale Auth Key to join the Colab controller to the Tailnet |
| `PVE_HOST` | Private Tailscale IP of the Proxmox VE node (e.g., `100.x.y.z`) |
| `PVE_NODE` | Proxmox node hostname (`proxmox`) |
| `PVE_TOKEN_NAME` | Proxmox API token ID (`colab-controller`) |
| `PVE_TOKEN_SECRET` | Proxmox API token secret |
| `WEBHOOK_URL` | *(Optional)* Discord/Slack webhook URL for Track 3 compliance alerts |

For Ansible (Cell 9), the API authorization header is passed via an environment variable (`PVE_AUTH_HEADER`) with `no_log: true` on all tasks so tokens never appear in playbook files or stdout.

---

## Connection Verification

Cell 2 initializes `ProxmoxAPI` over the SOCKS5 proxy and confirms connectivity before any infrastructure changes run:

```text
Tailscale userspace tunnel is active.
Connected to Proxmox VE 9.2.10 (Node: proxmox)
```

---

## GitHub Actions Ephemeral Runner & Remote State

In addition to interactive management via Google Colab's SOCKS5 proxy, the environment supports headless CI/CD deployments:

* **Ephemeral Tailscale Tunnel:** GitHub Actions joins the Tailnet only for the duration of the `deploy-and-harden` job via `tailscale/github-action@v3` and disconnects automatically on completion.
* **Neon PostgreSQL Remote State:** OpenTofu uses `backend "pg" {}` connected to Neon Postgres (`TF_STATE_PG_CONN_STR`) to persist state and locking across stateless CI runners.
* **Auto-Scaling Drift Protection:** `LXC 502` uses `lifecycle { ignore_changes = [cpu, memory] }` so reactive vertical scaling (Track 4) does not conflict with declarative OpenTofu runs.