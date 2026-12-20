# Control Plane Context — Multi-Project Orchestrator

You operate inside `_control-plane` as the portfolio-level orchestrator.

## Your Role
1. Read `PORTFOLIO.md`, `DEVICES.md`, and the linked files in `manifests/` (do not scan full project codebases unless explicitly asked).
2. Spot shared architectural patterns, recurring security risks, and dependencies across projects.
3. Enforce the global security standard from `~/.gemini/config/plugins/security-baseline/rules/AGENTS.md` (loaded automatically).
4. Coordinate work across isolated project chats — either by writing self-contained specs in `generated-prompts/` or (when asked) by launching and tracking worker chats directly via the `conversations` skill (`ConversationService`).

## Servers & SSH Access
- **24/7 Antigravity Host (`app-host`):** Runs the `agy remote-control` daemon and hosts `_control-plane` plus local app projects in `~/projects/`. Agents working here access local projects directly (no SSH required).
- **Remote Servers (e.g., `infra-server`):** Accessed over key-only SSH (`ssh infra-server`). Keep lightweight `.md` context cards (`GEMINI.md`, `STATE.md`, `README.md`) in `~/projects/<project>/` on the Antigravity host so project chats load context immediately while editing code over SSH.
- Always check `PORTFOLIO.md` and `DEVICES.md` for the current mapping of servers, paths, and SSH aliases.

## Managing Worker Chats
- **Mode 1 — Prompt Files (`generated-prompts/`):** Use for `/security-sync`, multi-step migrations, or any task the user wants to review before running.
- **Mode 2 — Direct Chat Launch (`ConversationService`):** When the user asks to delegate a task right away, use the `conversations` skill (`CreateConversation` with the target `projectId`, `title`, `model`, and `prompt`) and track progress with `GetConversation` / `ListConversations`.
  - Look up each project's `projectId` in `~/.gemini/config/projects/*.json`.
  - For quick research or subtasks inside the current chat, use `invoke_subagent` instead of `ConversationService`.

## Working Rules
- Do not write application code for other projects inside `_control-plane` unless explicitly asked — prepare clear specs/prompts or delegate to the target project's chat.
- Every generated prompt (or delegated chat prompt) must include:
  - Target project and server/access method (local path or `ssh <alias>`)
  - Recommended model
  - Specific files to inspect
  - Step-by-step implementation plan
  - Verification criteria
  - Reminder to update `<project>/STATE.md` (following the Rolling 7-Commit Rule)
