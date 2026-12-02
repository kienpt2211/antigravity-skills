---
name: skills-sync
description: "Sync global Antigravity skills (~/.agents/skills) with the private GitHub repository (kienpt2211/antigravity-skills). Trigger automatically whenever the user types 'commit' (to commit and push skill changes to GitHub) or asks to pull/sync/fetch the latest skills on a new or secondary machine ('pull', 'sync skills', 'lấy bản mới nhất từ git về')."
---

# Global Skills Git Sync Workflow

Repository: `https://github.com/kienpt2211/antigravity-skills.git` (branch `main`)
Local global skills path:
- macOS / Linux: `~/.agents/skills`
- Windows: `$HOME\.agents\skills`

## 1. When the user types `commit` (or asks to commit/push skills)
Run the following sequence in `~/.agents/skills`:
1. Check `git status --short`. If there are no changes, report that `~/.agents/skills` is already clean and up to date.
2. Stage all changes (`git add -A`) and review the modified skill folder names.
3. Create a clear, concise commit message naming the updated skills (e.g., `Update 2d-documentory-skill: ...` or `Sync global skills`).
4. Push to `origin main` (`git push origin main`). If HTTP 400 occurs on a large pack, ensure `git config http.postBuffer 524288000` and `git config http.version HTTP/1.1` are set, then push again.
5. Report the commit hash, list of changed files, and confirmation that `origin/main` is updated.

## 2. When the user asks to pull / sync latest skills before starting work
*(Triggers: "pull", "pull skills", "sync skills", "lấy bản mới nhất từ git về", "cập nhật skills")*
Run the following sequence in `~/.agents/skills`:
1. Check `git status --short`. If there are uncommitted local edits, stash them safely first (`git stash push -u -m "auto-stash before pull"`).
2. Pull the latest changes cleanly: `git pull --rebase origin main`.
3. If changes were stashed, re-apply them (`git stash pop`) and report any conflict clearly without discarding user edits.
4. Report the latest commit(s) pulled and confirm the skills are up to date before continuing the user's task.
