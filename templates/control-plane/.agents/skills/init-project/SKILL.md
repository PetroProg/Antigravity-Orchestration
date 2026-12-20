---
name: init-project
description: >-
  Onboards a new or existing project into _control-plane orchestration: creates GEMINI.md and STATE.md, verifies Git exclusions, links files into manifests/, and adds an entry to PORTFOLIO.md. Use with /init-project.
---

# Skill: /init-project

When the user asks to onboard `<project>` (with an optional local path or remote SSH server):

1. Locate the project and briefly inspect its stack (`README.md`, `Dockerfile`, `compose.yaml`, `package.json`, `go.mod`, `requirements.txt` — avoid reading the full codebase).
   - If the project runs on a remote server over SSH, create a lightweight folder `~/projects/<project>/` on the Antigravity host for its `.md` context cards (`GEMINI.md`, `STATE.md`).
2. Create in the project root (or its local context folder):
   - `GEMINI.md`: server/SSH access (if remote), stack, critical security zones, verification commands, recommended models, and a `Git & GitHub` checklist (`git status` / `git diff` before commit and push).
   - `STATE.md`: current date, **Current Status** (following the Rolling 7-Commit Rule), and 2–5 short **Open Tasks & Risks**.
3. If the project has a `.git` directory, verify that `GEMINI.md` and `STATE.md` are ignored (add them to `.git/info/exclude` if no global `core.excludesfile` is configured).
4. Link `manifests/<project>-GEMINI.md` and `manifests/<project>-STATE.md` (`ln -sf` on Linux/macOS, `New-Item -ItemType HardLink` on Windows).
5. Add a row for the project to `PORTFOLIO.md` (and update `DEVICES.md` if a new server was introduced).
6. Report the created files and remind the user to add the project folder in Antigravity so it gets a registered `projectId`.
