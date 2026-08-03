---
name: sync
description: Commit & push a shared topic to the claude-workspace GitHub repo, or pull the latest topics from it — keeps versioned topics in sync across machines/people
argument-hint: [topic-slug | pull]
allowed-tools: Read, Write, Edit, Glob, Bash(echo *), Bash(ls *), Bash(git -C * status), Bash(git -C * status *), Bash(git -C * pull *), Bash(git -C * add *), Bash(git -C * commit *), Bash(git -C * push), Bash(git -C * push *), Bash(git -C * log *), Bash(git -C * diff *), Bash(git -C * remote *), Bash(git -C * branch *)
---

# Sync a Topic (commit + push, or pull)

Syncs the topics git repo (`claude-workspace` on GitHub) with the local
`~/topics` folder. Two modes:

- `/topics:sync <topic-slug>` — commit & push one topic (publishing it first
  if it is not yet shared).
- `/topics:sync pull` — only pull the latest shared topics from GitHub.

**Topics root**: resolve it by running `echo "${TOPICS_ROOT:-$HOME/topics}"` —
it is `$TOPICS_ROOT` if that environment variable is set, otherwise `~/topics/`.
In the steps below, `<root>` means this resolved path.

## Context

`<root>` is itself the git repo (branch `main`, remote = the private GitHub
repo `claude-workspace`). Its `.gitignore` is a **whitelist**: everything is
ignored by default, and each shared topic is explicitly re-included with a
`!/topic-slug/` line. Non-listed topics stay local and must never be pushed.

## Instructions

1. **Sanity checks**:
   - Verify `<root>` is a git repo with a remote: `git -C <root> remote -v`.
     If not, stop and tell the user the topics repo is not set up (offer to
     initialize it: whitelist `.gitignore`, `README.md`, private GitHub repo).

2. **Pull first, in every mode**: run `git -C <root> pull --rebase`.
   - If it fails because of uncommitted local changes to tracked files,
     show `git -C <root> status --short`, and ask the user whether to commit
     them (continue with the push flow below) or abort.
   - If there are rebase conflicts, stop and show the conflicting files —
     never resolve them silently.

3. **Pull mode** (`$ARGUMENTS` is `pull` or empty with a clean working tree):
   summarize what came in (`git -C <root> log --oneline ORIG_HEAD..HEAD` and
   files changed) and stop here. If nothing came in, say the repo was already
   up to date.

4. **Determine the topic to push** (push mode):
   - If `$ARGUMENTS` is a topic slug, target `<root>/<slug>/` (error if the
     folder does not exist — suggest `ls <root>`).
   - Otherwise, if `git -C <root> status --short` shows changes in exactly one
     topic folder, use that one.
   - Otherwise, list the candidates and have the user choose.

5. **Publish if needed**: if `.gitignore` has no `!/<slug>/` line:
   - Confirm with the user that this topic should be shared (it may contain
     sensitive files — name any PDFs or data files found in the folder).
   - Add `!/<slug>/` under the `# Topics partagés` section of `.gitignore`.
   - Add a row for the topic in the `## Topics partagés` table of
     `<root>/README.md` (link to its `CONTEXT.md`, one-line description taken
     from the topic's CONTEXT.md problem statement).

6. **Commit & push**:
   - Stage the topic folder plus `.gitignore` and `README.md` if modified:
     `git -C <root> add <slug> .gitignore README.md`
   - Also stage `RECAP.md` if it is tracked and modified.
   - Verify with `git -C <root> status --short` that **only** intended files
     are staged — nothing from non-shared topics.
   - Commit: `Publish topic <slug>` (first time) or `Update topic <slug>`,
     with a one-line body summarizing what changed. End the message with the
     Co-Authored-By line if the session conventions require one.
   - `git -C <root> push`.

7. **Confirm**: show the commit hash, the files pushed, and the repo URL.
