# Antigravity Multi-Agent Orchestration Kit

A lightweight Hub-and-Spoke template for managing multiple projects in **Google Antigravity** — locally or 24/7 on a headless Linux host.

## Architecture (3 Tiers)

```text
Tier 1 · Global Plugin (auto-loaded everywhere)
~/.gemini/config/plugins/security-baseline/rules/AGENTS.md

Tier 2 · Control Plane (_control-plane / Hub)
~/projects/_control-plane/
├── GEMINI.md             # Orchestrator rules (delegates, never writes app code)
├── PORTFOLIO.md          # Projects, servers, stacks, risks, and models
├── DEVICES.md            # Servers, SSH aliases, and devices
├── manifests/            # Symlinks (Linux/macOS) or HardLinks (Windows) to project docs
├── generated-prompts/    # Self-contained task specs
└── .agents/skills/       # /init-project, /security-sync

Tier 3 · Isolated Projects (Spokes)
~/projects/<project>/
├── GEMINI.md             # Compact project passport (auto-loaded)
└── STATE.md              # Rolling status (last 7 commits) & open risks
```

## Key Ideas

- **Clean context:** Each project chat loads only `security-baseline` and its own `GEMINI.md`. `_control-plane` reads only `PORTFOLIO.md`, `DEVICES.md`, and `manifests/*`.
- **24/7 host & multi-server SSH:** Run `agy remote-control serve` on a Linux host and connect from any device (`https://antigravity.google.com`). Keep remote server projects as lightweight `.md` cards on the host and edit code over key-only `ssh <alias>`.
- **Two delegation modes:** Write reviewable specs to `generated-prompts/` (**Mode 1**), or launch isolated project chats directly via the `conversations` skill / `ConversationService` (**Mode 2**).
- **Compact state:** Agents auto-update `STATE.md` using a **Rolling 7-Commit Rule** (older history stays in `git log`).

## Quick Start

**Linux / macOS:**
```bash
git clone https://github.com/PetroProg/Antigravity-Orchestration.git
cd Antigravity-Orchestration
chmod +x scripts/install.sh && ./scripts/install.sh
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/PetroProg/Antigravity-Orchestration.git
cd Antigravity-Orchestration
.\scripts\install.ps1
```

The installer sets up `security-baseline`, initializes `~/projects/_control-plane`, and adds `GEMINI.md` + `STATE.md` to `~/.gitignore_global` so local docs are never committed.

## Daily Workflow

- **Onboard a project:** Run `/init-project <name> <path-or-ssh-alias>` in `_control-plane`.
- **Security audit:** Run `/security-sync` in `_control-plane` to generate fix prompts (or delegate directly).
- **Models:**
  - **Pro / Opus / Orchestrator** — `_control-plane` planning and audits
  - **Sonnet / Standard** — feature work and bug fixes
  - **Flash** — small tweaks, docs, and clear checklists
