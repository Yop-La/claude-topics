---
name: save
description: Save or update a topic's CONTEXT.md (progress, next steps, git state of repos) to preserve context from one session to the next
argument-hint: [topic-slug (optional)]
allowed-tools: Read, Write, Edit, Glob, Bash(echo *), Bash(ls *), Bash(pwd), Bash(test *), Bash(git -C * status), Bash(git -C * branch --show-current), Bash(git -C * diff --stat), Bash(git -C * log --oneline -5), Bash(bash *topics-sync.sh), Bash(python3 *presence.py *)
---

# Save a Topic

Updates a topic's `CONTEXT.md` to checkpoint progress before an interruption.

**Topics root**: resolve it by running `echo "${TOPICS_ROOT:-$HOME/topics}"` —
it is `$TOPICS_ROOT` if that environment variable is set, otherwise `~/topics/`.
In the steps below, `<root>` means this resolved path.

## Instructions

1. **Determine the topic**:
   - If `$ARGUMENTS` is provided, target `<root>/$ARGUMENTS/`.
   - Otherwise, if the `cwd` matches a folder under `<root>`, use it.
   - Otherwise, list active topics (`ls <root>`, excluding `_archive`) and have
     the user choose.
   - If the topic does not exist, suggest `/topics:new`.

2. **Sync, check other sessions, then read the existing `CONTEXT.md`**:
   - If `<root>/.sync/topics-sync.sh` exists, run it first
     (`bash <root>/.sync/topics-sync.sh`) so the file includes what other
     machines or sessions wrote.
   - If `<root>/.sync/presence.py` exists, run
     `python3 <root>/.sync/presence.py noter <topic-slug>`: it records this
     session on the topic and prints any **other active session** on it. If
     there is one, tell the user (machine, since when, folder) before writing.
   - Then read `CONTEXT.md` (freshly, even if you read it earlier in the
     session) to know the current state and linked repos.

3. **Collect git state** for each repo in the *Repos & branches involved* section:
   - `git -C <repo> branch --show-current`
   - `git -C <repo> status` (modified/staged files)
   - `git -C <repo> diff --stat` (summary of changes)
   - `git -C <repo> log --oneline -5` (recent commits)
   Update the noted branch if it changed.

4. **Ask the user for progress**:
   - What moved forward since the last save
   - What is left to do
   - Blockers or important decisions

5. **Update `CONTEXT.md` with targeted edits only**: use Edit on the
   changed lines, or append at the end of the file. **Never rewrite the whole
   file** (no full Write of an existing `CONTEXT.md`): another session may have
   added content since you last read it. If another session is active on the
   topic, prefer appending a dated block at the end of the file. Sections:
   - **Updated**: today's date
   - **Status**: `in-progress` / `blocked` / `done` depending on the state
   - **Repos & branches involved**: up-to-date branches, notable modified files
   - **Work done**: append the progress
   - **Next Steps**: check off what is done, add what remains
   - **Notes** / **Key files**: complete if relevant
   Preserve all content that is still valid.

6. **Refresh the `RECAP.md`**: update `<root>/RECAP.md` — regenerate **only**
   its `## 🚧 In progress` section from the `CONTEXT.md` files of active topics,
   and the `**Updated**` date. **Never** touch the `## 🏆 Achievements` section.
   If `RECAP.md` does not exist, create it from the template described in the
   `/topics:recap` skill. The exact procedure for regenerating the *In progress*
   section is the one in the `/topics:recap` skill.

7. **Sync again**: if `<root>/.sync/topics-sync.sh` exists, run it so the
   update reaches the other machines.

8. **Confirm**: show a short summary (Status, remaining Next Steps) of what was
   saved, and note that the shareable `RECAP.md` was refreshed.
