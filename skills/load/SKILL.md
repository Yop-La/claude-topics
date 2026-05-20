---
name: load
description: Reload a topic's context (problem, work done, next steps, repos) to resume work after an interruption or a context switch
argument-hint: [topic-slug (optional)]
allowed-tools: Read, Glob, Grep, Bash(echo *), Bash(ls *), Bash(git -C * status), Bash(git -C * branch --show-current), Bash(git -C * checkout *)
---

# Reload a Topic

Restores the context of a previously saved topic so you can resume work.

**Topics root**: resolve it by running `echo "${TOPICS_ROOT:-$HOME/topics}"` —
it is `$TOPICS_ROOT` if that environment variable is set, otherwise `~/topics/`.
In the steps below, `<root>` means this resolved path.

## Instructions

1. **Find the topic**:
   - If `$ARGUMENTS` is provided, target `<root>/$ARGUMENTS/CONTEXT.md`.
   - Otherwise, list the folders under `<root>` (excluding `_archive` and
     `README.md`), showing each one's **Status** and **title**, then have the
     user choose.
   - If the root is empty, say no topic exists and suggest `/topics:new`.

2. **Read the `CONTEXT.md`** and present a concise summary:
   - Title and status of the topic
   - Problem
   - Work done
   - Remaining Next Steps
   - Blockers / important notes

3. **Check the state of the linked repos**: for each entry in
   *Repos & branches involved*:
   - `git -C <repo> branch --show-current` — compare to the noted branch
   - If the current branch differs, ask the user whether to switch
     (`git -C <repo> checkout <branch>`)
   - `git -C <repo> status` — flag any work in progress

4. **Read the files** listed in *Key files* and browse the contents of the
   topic folder (`ls`) to rebuild context from files dropped in by the user.

5. **Propose a resume plan** based on the *Next Steps* section. Ask the user
   where they want to start.
