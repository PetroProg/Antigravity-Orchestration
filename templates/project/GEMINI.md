# Project: <project-name>

## Server & Access
- **Location:** `app-host` (local at `~/projects/<project-name>`) — or remote over SSH (`ssh infra-server`, path `~/projects/<project-name>`).
- **Exposure:** Bound to `127.0.0.1:<port>` behind Tailscale Serve HTTPS (adjust if public).

## Stack & Architecture
- Language, framework, database, and container setup (e.g., Python 3.12, FastAPI, SQLite, Docker with non-root `USER`).
- Main directories: `app/`, `web/`, `tests/`.

## Critical Zones & Rules
- Never commit `.env`, secrets, keys, session files, local databases, or personal data.
- Keep `GEMINI.md` and `STATE.md` out of Git commits.
- Validate all external input, use parameterized SQL, pin Docker image tags, and set explicit timeouts on outbound network calls.

## Verification Commands
- Build & run: `docker compose up -d --build`
- Tests: `<test command>`

## Recommended Models
- Feature work & bug fixes: Balanced coding model (Sonnet / Standard).
- Small UI/doc tweaks or clear checklists: Fast model (Flash).

## Git & GitHub
- After significant changes, check `.git` and the configured remote, commit cleanly, and push (`git push`).
- Always review `git status` and `git diff` before committing to ensure no secrets, databases, `GEMINI.md`, or `STATE.md` are staged.
