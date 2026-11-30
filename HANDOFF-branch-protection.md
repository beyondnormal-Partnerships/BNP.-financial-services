# Handoff: Branch Protection Work (paused)

**Repo:** `beyondnormal-partnerships/bnp.-financial-services`
**Session branch:** `claude/busy-bohr-20qpp8`
**Status:** Not started. Blocked on a missing credential. No repo changes, commits or PRs were made.

## What was verified (evidence)

| Check | Result |
|---|---|
| `GH_ADMIN_TOKEN` present in container | **NOT set** (checked for presence only; value never printed) |
| Current git branch | `claude/busy-bohr-20qpp8` |
| Repo files changed | None (this handoff file is the only addition, uncommitted) |

## Why it is blocked

The container was created without `GH_ADMIN_TOKEN`. Environment variables are read at container start, so a new session is needed after the variable is added. The in-session GitHub MCP tools are also scoped to this repo and are not a substitute for an admin token on branch protection.

## To pick it up

1. In the session title bar, open the cloud environment menu, then **Edit**.
2. Add `GH_ADMIN_TOKEN`. Use **Network secrets** (or **API credentials**) if offered. Otherwise add it as an environment variable.
3. Token permissions needed:
   - Fine-grained PAT: **Administration: write** on this repo.
   - Classic PAT: `repo` scope, and the token owner must be a repo admin.
4. Start a **new session** on this repo.
5. Do **not** paste the token into chat.
6. First command in the new session (presence check only):
   ```bash
   [ -n "$GH_ADMIN_TOKEN" ] && echo "set (len ${#GH_ADMIN_TOKEN})" || echo "NOT set"
   ```
7. Re-state the request. Details below.

## Missing detail: you must supply this

The original branch protection request is not in this session's context, so none of the specifics were assumed. Decide and state:

- [ ] Which branch(es) to protect (for example `main`)
- [ ] Required pull request reviews (count, dismiss stale reviews, code owners)
- [ ] Required status checks. This repo has a `version-bump` GitHub Action and `scripts/check.py`; say whether either should be required.
- [ ] Block force pushes and deletions
- [ ] Enforce for admins (yes/no)
- [ ] Linear history or signed commits (yes/no)

## Plan for the new session

1. Confirm the token is set (step 6 above).
2. Read the current protection on the target branch and show it to you (read-only).
3. Show you the exact change as a diff of settings and **ask permission before applying**.
4. Apply, then re-read the settings and show the result as evidence.
5. Remind you if any follow-up remains.

## Definition of done (proposed, please confirm)

The settings read back from GitHub match the list you approved, and the read-back output is shown to you.
