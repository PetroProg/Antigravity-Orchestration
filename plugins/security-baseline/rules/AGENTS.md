# Global Security Baseline (All Projects)

Mandatory baseline security rules for all agents across every project. If a project-level instruction conflicts with this baseline, follow the stricter rule unless explicitly waived for an isolated test environment. If rules conflict, always ask the user before proceeding.

## 1. Secrets & Configuration
- Never put passwords, API keys, tokens, private keys (`.pem`, `.key`), certificates, or real database dumps into source code, commit history, or repositories.
- Pass secrets via environment variables, `.env` files, or orchestrator secrets. Always verify `.env` is in `.gitignore` before creating it.
- Keep only safe templates in repositories (for example, `.env.example` with empty values or placeholders like `changeme_local`).

## 2. Containers & Environment
- Pin explicit base image versions and package versions in `Dockerfile` / `Containerfile`. Avoid `:latest` and never enable `privileged: true` without an explicit request.
- Run container processes as a non-root `USER` whenever the base image and workload support it.
- Do not expose unnecessary ports or mount sensitive host paths (`/`, `/etc`, `/var/run/docker.sock`, home folders with keys) without explicit necessity and a clear risk warning.

## 3. Networking, Databases & Input Validation
- Use only parameterized queries / prepared statements for SQL. Never concatenate user input into SQL strings.
- Follow the principle of least privilege for database and service accounts.
- Validate and normalize all external input (HTTP parameters, headers, uploaded files, CLI arguments, external API responses) and set explicit timeouts on network calls.
- Never log passwords, tokens, session keys, secret headers, or personal data in plain text.

## 4. Test & Sandbox Environments
- Weakening protections or using test credentials is allowed only for local, isolated sandboxes upon explicit user request and must be clearly labeled as unsafe for production.

## 5. Agent Behavior & State Tracking
- Do not modify files or configs outside the current task without an explicit request.
- If you discover a leaked secret or critical vulnerability, flag it clearly and propose a safe fix.
- After making changes, briefly summarize: (1) affected files, (2) key security changes, and (3) remaining risks or manual checks.
- If the current project root contains a `STATE.md` file, automatically update its date, **Current Status**, and **Open Tasks & Risks** after any significant change (bug fix, new feature, security fix) using the **Rolling 7-Commit Rule**:
  - Under **Current Status**, keep 1–2 short bullets describing the current deployment/state plus a list of completed changes covering **at most the last 7 commits** (rolling window: drop older entries as you add new ones — never turn `STATE.md` into a full changelog).
  - Use `git log` in the project repository whenever older history is needed.
  - Under **Open Tasks & Risks**, keep only active, unresolved items (2–5 short bullets; remove completed ones).
