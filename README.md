# Command Center

Visual status of every work project. Generated from `../rl-systems/areas/*.md`.

- Local copy: open `index.html` (has "Open workspace" buttons that launch VS Code on this PC).
- Online copy (any device): private claude.ai artifact, URL below. Read-only; no VS Code buttons.

Update flow: edit an area file → `node ../rl-systems/scripts/build-dashboard.mjs` → ask Claude to
republish the online copy (publish `centro-de-mando/online.html`, same URL).

## Resume-session buttons (local copy only)

The build script scans `~/.claude/projects/` and attaches each project's most recent
Claude Code session id to its area (matching the workspace folder's sanitized path,
trying the current path, the old `C:/Users/Jose Daniel/work/<ws>` path, and per-folder
overrides). Two kinds of button appear on the **local copy only**:

- **Header — ⟳ Continue this chat**: a blue one-click link to
  `vscode://anthropic.claude-code/open?session=<id>` for the command-center's own
  session. The VS Code deep-link resumes a session reliably only when that session's
  folder is the open workspace — true for the command center, so this one works in one
  click.
- **Project cards — ▶ Resume (copy cmd)**: copies `claude --resume <id>` to the
  clipboard. Paste it in any Claude Code terminal to resume that conversation. The CLI
  searches every project on the machine, so this works even for sessions orphaned when
  their folders moved (2026-11-27) — which the folder-scoped VS Code deep-link cannot
  find. (The deep-link is intentionally NOT used on project cards for that reason.)

Session ids are **stripped from `online.html`** (the `vscode://` scheme is useless
off-device and the ids reveal local work), so both button kinds are local-file only.
Re-running the build refreshes the ids, so the buttons always point at the latest
session per folder.

Online URL: https://claude.ai/artifact/9At5opBftHjQChka5eQdTC (pinned in the claude.ai sidebar)
Publish file: `centro-de-mando/online.html` (generated; do not edit by hand).
