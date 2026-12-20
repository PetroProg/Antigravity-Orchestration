# Antigravity Multi-Agent Orchestration Kit

A simple, ready-to-use template and guide for **Hub-and-Spoke multi-project orchestration** in **Google Antigravity** — works locally on Windows/macOS/Linux or 24/7 on a headless Linux host with Remote Control and multi-server SSH.

---

## 1. How It Works (3 Tiers)

```text
Tier 1 · Global Plugin (auto-loaded in every project and chat)
~/.gemini/config/plugins/security-baseline/
├── plugin.json
└── rules/AGENTS.md            # Security rules + auto-updating STATE.md (last 7 commits)

        │ (inherited automatically)
        ▼

Tier 2 · Control Plane (_control-plane / Hub)
~/projects/_control-plane/
├── GEMINI.md                  # Orchestrator instructions (delegates, never writes app code)
├── PORTFOLIO.md               # Map of all projects, servers, stacks, risks, and models
├── DEVICES.md                 # Inventory of servers, SSH aliases, and client devices
├── manifests/                 # Symlinks (Linux/macOS) or HardLinks (Windows) to project docs
├── generated-prompts/         # Self-contained task specs for manual review / execution
└── .agents/skills/
    ├── init-project/SKILL.md  # /init-project — onboard a local or remote SSH project
    └── security-sync/SKILL.md # /security-sync — portfolio-wide security audit

        │ (Mode 1: generated prompts · Mode 2: direct chat launch via ConversationService)
        ▼

Tier 3 · Isolated Projects (Spokes)
~/projects/<project-name>/
├── GEMINI.md                  # Compact project passport (auto-loaded, 1–3 KB)
└── STATE.md                   # Live status (last 7 commits) & open risks (read on demand)
```

### Why This Setup Works
1. **Clean Context & Lower Token Cost:** A worker chat inside `example-app` only sees `security-baseline` and `example-app/GEMINI.md` — never unrelated code from other projects.
2. **Fast Portfolio Oversight:** `_control-plane` reads only `PORTFOLIO.md`, `DEVICES.md`, and `manifests/*`. It spots shared risks (like `:latest` Docker tags or missing non-root `USER`) without scanning every repository.
3. **Always-Fresh, Compact State:** Agents automatically update `STATE.md` after meaningful work using the **Rolling 7-Commit Rule** — keeping only the latest 7 commits and active risks so status files stay short and readable (full history stays in `git log`).
4. **Two Delegation Modes:** Generate reviewable prompt files in `generated-prompts/`, or let `_control-plane` launch and monitor isolated project chats directly.

---

## 2. 24/7 Headless Host & Multi-Server Topology

You can run this setup locally on a laptop/desktop, or host it **24/7 on a dedicated Linux machine**:

- **Always-On Antigravity Host:** Run `agy remote-control serve` as a background user service (`systemd`). Access all projects and chats from your phone, laptop, or desktop via `https://antigravity.google.com` or over Tailscale SSH.
- **Local App Projects:** Projects stored on the Antigravity host live in `~/projects/<project>/` and are edited directly by agents with no SSH hop.
- **Remote Server Projects (SSH):** Projects running on a separate server (for example, an always-on monitoring or VPN/DNS box) keep a lightweight folder on the Antigravity host containing only `.md` context cards (`GEMINI.md`, `STATE.md`, `README.md`). Their chats immediately load the local context cards and connect to the remote server via key-only `ssh <alias>` to edit and deploy code.
- **Device & Network Map:** `DEVICES.md` records every server, client device, hardware limit, and SSH alias in one place.

---

## 3. Two Ways to Delegate Tasks

| Mode | How It Works | Best For |
| :--- | :--- | :--- |
| **Mode 1: Prompt Files** | `_control-plane` writes a self-contained spec into `generated-prompts/<task>.md`. You review it and paste/run it in the target project chat. | `/security-sync`, big migrations, or changes you want to review first. |
| **Mode 2: Direct Chat Launch** | `_control-plane` uses the built-in `conversations` skill (`ConversationService`) to start a new chat directly in the target project (using its `projectId` from `~/.gemini/config/projects/*.json`) and tracks its status. | Quick delegation across multiple projects without manual copy-paste. |

> **Tip:** Use `invoke_subagent` for quick research or subtasks inside a single chat; use `ConversationService` when launching an isolated worker chat in another project.

---

## 4. Quick Start

### Linux / macOS / Headless Server
```bash
git clone https://github.com/PetroProg/Antigravity-Orchestration.git
cd Antigravity-Orchestration
chmod +x scripts/install.sh
./scripts/install.sh
```

### Windows (PowerShell)
```powershell
git clone https://github.com/PetroProg/Antigravity-Orchestration.git
cd Antigravity-Orchestration
.\scripts\install.ps1
```

What the installer does:
1. Installs the global `security-baseline` plugin into `~/.gemini/config/plugins/security-baseline/`.
2. Adds `GEMINI.md` and `STATE.md` to a global `~/.gitignore_global` (`core.excludesfile`) so they are **never accidentally committed** to project repos (pass `-SkipGlobalGitIgnore` on Windows to skip).
3. Creates `~/projects/_control-plane` from the templates (`GEMINI.md`, `PORTFOLIO.md`, `DEVICES.md`, and skills) if it does not already exist.

---

## 5. Daily Workflow

### Onboard a Project
Open a chat in `_control-plane` and run:
```text
/init-project <project-name> <path-or-ssh-alias>
```
Or set it up manually by copying `templates/project/GEMINI.md` and `STATE.md` into the project root (or its local context folder for remote SSH projects) and linking them into `_control-plane/manifests/`:

- **Linux / macOS:**
  ```bash
  ln -sf ~/projects/<proj>/GEMINI.md ~/projects/_control-plane/manifests/<proj>-GEMINI.md
  ln -sf ~/projects/<proj>/STATE.md  ~/projects/_control-plane/manifests/<proj>-STATE.md
  ```
- **Windows (HardLink on the same drive — no admin rights needed):**
  ```powershell
  New-Item -ItemType HardLink -Path "$HOME\projects\_control-plane\manifests\<proj>-GEMINI.md" -Target "$HOME\projects\<proj>\GEMINI.md"
  New-Item -ItemType HardLink -Path "$HOME\projects\_control-plane\manifests\<proj>-STATE.md"  -Target "$HOME\projects\<proj>\STATE.md"
  ```

### Run a Portfolio-Wide Security Audit
In `_control-plane`, run:
```text
/security-sync
```
The orchestrator checks `PORTFOLIO.md`, `DEVICES.md`, and `manifests/*` against `security-baseline`, creates fix prompts in `generated-prompts/<project>-security.md`, and prints a summary table. From there, run each prompt manually or ask `_control-plane` to delegate them directly via `conversations`.

### Choose the Right Model
| Task | Recommended Tier | Why |
| :--- | :--- | :--- |
| `_control-plane` planning, `/security-sync`, cross-project audits | **Strong reasoning** (Pro / Opus / Orchestrator) | Small context (`PORTFOLIO.md` + `manifests/`), high-leverage decisions |
| Feature work or bug fixes in a single project | **Balanced coding** (Sonnet / Standard) | Best mix of code quality, speed, and quota efficiency |
| Small UI/doc tweaks or running a clear checklist prompt | **Fast** (Flash) | Fastest turnaround and lowest quota usage |
| Complex multi-file bugs or migrations | **Orchestrator** or `/plan` | Plan thoroughly first, then execute cleanly |

---

## 6. Keeping Local Orchestration Files Out of Git

`GEMINI.md` and `STATE.md` often describe local paths, server names, or personal context and should stay out of public repositories:
- **Global (recommended):** Configured automatically by `install.sh` / `install.ps1` via `~/.gitignore_global`.
- **Per-repo:** Add `GEMINI.md` and `STATE.md` to `.git/info/exclude` without touching the project's shared `.gitignore`.

---

## 7. Repository Layout

```text
.
├── plugins/security-baseline/      # Tier 1 global plugin (rules/AGENTS.md + plugin.json)
├── templates/
│   ├── control-plane/              # Tier 2 Hub templates (GEMINI, PORTFOLIO, DEVICES, skills)
│   └── project/                    # Tier 3 Spoke templates (GEMINI.md, STATE.md)
├── scripts/
│   ├── install.sh                  # Linux / macOS installer
│   └── install.ps1                 # Windows PowerShell installer
└── README.md
```
