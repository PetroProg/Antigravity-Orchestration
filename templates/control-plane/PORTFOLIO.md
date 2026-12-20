# Portfolio Map

*Updated: YYYY-MM-DD*

## Servers & Antigravity Host

| Server | SSH Alias | Address (VPN / LAN) | Projects Directory | Role |
| :--- | :--- | :--- | :--- | :--- |
| **`app-host`** | local / `ssh app-host` | `100.x.y.10` / `192.168.1.10` | `~/projects` | 24/7 Antigravity host (`agy remote-control`, `_control-plane`) + main Docker app server |
| **`infra-server`** | `ssh infra-server` | `100.x.y.20` / `192.168.1.20` | `~/projects` | Always-on infrastructure server (monitoring, DNS, VPN control) |

## Local / Helper Projects

| Project | Location | Stack & Infrastructure | Critical Zones & Security | Manifests | Recommended Model |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **dotfiles-setup** | `app-host`: `~/projects/dotfiles-setup` | Bash / PowerShell scripts | No secrets or credentials in scripts; safe rollback | `manifests/dotfiles-setup-GEMINI.md`, `manifests/dotfiles-setup-STATE.md` | Fast (Flash) |

## Server Projects (Local & Remote SSH)

*App projects on `app-host` are accessed locally. Remote projects on `infra-server` keep lightweight `.md` cards (`GEMINI.md`, `STATE.md`) on `app-host`, while code changes run over `ssh infra-server`. All manifests are linked in `manifests/`.*

| Project | Server / Access | Path on Server | Stack & Infrastructure | Critical Zones & Security | Manifests | Recommended Model |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **example-app** | `app-host` (local) | `~/projects/example-app` | Python 3.12 / Go, FastAPI / Chi, SQLite / Postgres, Docker (`appuser`) | `.env` (`0600`), parameterized SQL, non-root `USER`, pinned image tags, explicit timeouts | `manifests/example-app-GEMINI.md`, `manifests/example-app-STATE.md` | Balanced (Sonnet) |
| **infra-monitor** | `infra-server` (`ssh infra-server`) | `~/projects/infra-monitor` | Python 3.12, FastAPI, Docker, Tailscale Serve | Read-only (no `docker.sock`), `.env` secrets, non-root `USER`, keep `GEMINI.md`/`STATE.md` out of Git | `manifests/infra-monitor-GEMINI.md`, `manifests/infra-monitor-STATE.md` | Balanced (Sonnet) |
