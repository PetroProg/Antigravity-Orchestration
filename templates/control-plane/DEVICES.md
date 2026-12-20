# Devices Map

*Updated: YYYY-MM-DD*

Inventory of servers, workstations, and mobile devices on your private network (e.g., Tailscale + home LAN).

## Servers & Workstations

| Device | Network (VPN / LAN) | OS & Role | Hardware (CPU / RAM / Storage) | Notes, Limits & Security | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`app-host`** | `app-host` (`100.x.y.10`) · LAN `192.168.1.10` | Ubuntu Server LTS — 24/7 Antigravity host (`agy remote-control`, `_control-plane`) + Docker apps | 4c/8t, 16 GB RAM, 256 GB NVMe | Key-only SSH, UFW enabled, Tailscale Serve HTTPS, sleep disabled | Active (24/7) |
| **`infra-server`** | `infra-server` (`100.x.y.20`) · LAN `192.168.1.20` | Ubuntu Server LTS — lightweight infra (monitoring, DNS, VPN control) | 2c/2t, 4 GB RAM, 256 GB SSD | Keep workloads light; non-root containers; Tailscale Serve perimeter | Active (24/7) |
| **`workstation`** | `workstation` (`100.x.y.30`) | Windows / macOS / Linux — daily desktop, optional local GPU worker (Ollama), Antigravity Remote Control client | Desktop CPU + GPU, 32 GB RAM | Connects to `app-host` via `https://antigravity.google.com` or `ssh app-host` | Active |

## SSH Aliases

Configure key-only SSH aliases in `~/.ssh/config`:

| SSH Alias | Target Server | User | Address | Auth | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ssh app-host` | `app-host` | `<user>` | `100.x.y.10` | `~/.ssh/id_ed25519` | Antigravity host and app containers |
| `ssh infra-server` | `infra-server` | `<user>` | `192.168.1.20` | `~/.ssh/id_ed25519` | Infrastructure services (monitoring, DNS, VPN) |

## Mobile & Client Devices

| Device | Network (VPN / LAN) | OS & Role | Notes | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Phone** | `phone` (`100.x.y.40`) | Android / iOS — mobile client for Antigravity Remote Control & self-hosted PWAs | Connects over Tailscale | Active |
