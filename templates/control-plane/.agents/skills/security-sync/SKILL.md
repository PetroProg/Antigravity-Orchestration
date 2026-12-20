---
name: security-sync
description: >-
  Portfolio-wide security audit: compares PORTFOLIO.md, DEVICES.md, and manifests/* against the global security-baseline plugin and generates self-contained fix prompts in generated-prompts/. Use with /security-sync or when asked to run a security sync.
---

# Skill: /security-sync

1. Read `PORTFOLIO.md`, `DEVICES.md` (if present), and all files in `manifests/` (`*-GEMINI.md`, `*-STATE.md`).
2. Compare each project's current setup and open risks against the global `security-baseline` rules.
3. Identify recurring portfolio-wide gaps (secrets and `.env` permissions, non-root Docker `USER`, pinned image tags, parameterized SQL, input validation and network timeouts, log sanitization, exposed ports or host mounts).
4. For each project with open security risks, create or update `generated-prompts/<project>-security.md` with:
   - Target project, server/access method (local path or `ssh <alias>`), and recommended model
   - Goal and identified security risks
   - Specific files to inspect
   - Step-by-step fix plan
   - Verification criteria and a reminder to update `<project>/STATE.md`
5. Print a concise summary table: `Project -> Key Risks -> Prompt File -> Recommended Model`.
6. If the user asks to execute fixes immediately, offer to launch isolated project chats directly using the `conversations` skill (`ConversationService`).
