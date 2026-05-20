---
name: close
description: Close a finished topic — sets its status to done and moves its folder into _archive/
argument-hint: [topic-slug]
allowed-tools: Read, Write, Edit, Glob, Bash(echo *), Bash(ls *), Bash(mkdir *), Bash(mv *)
---

# Close a Topic

Archives a finished topic to keep the topics root clean.

**Topics root**: resolve it by running `echo "${TOPICS_ROOT:-$HOME/topics}"` —
it is `$TOPICS_ROOT` if that environment variable is set, otherwise `~/topics/`.
The archive lives at `<root>/_archive/`. In the steps below, `<root>` means this
resolved path.

## Instructions

1. **Determine the topic**: use `$ARGUMENTS` as the slug. If no argument, list
   the active topics (`ls <root>`, excluding `_archive`) and have the user
   choose. If the folder does not exist, say so.

2. **Read the `CONTEXT.md`** and present a final recap (work done, remaining
   next steps). If any *Next Steps* are still open, ask for confirmation before
   archiving.

3. **Update `CONTEXT.md`**:
   - **Status**: `done`
   - **Updated**: today's date

4. **Archive**: move the whole folder
   `mv <root>/<slug> <root>/_archive/<slug>`
   (create `_archive/` first if needed with `mkdir -p`).

5. **Update the `RECAP.md`**: in `<root>/RECAP.md` —
   - insert at the **top** of the `## 🏆 Achievements` list the line
     `- **<today's date>** — <topic title>: <one-line summary of the work
     done>` (the summary is derived from the *Work done* section of the
     `CONTEXT.md` read in step 2);
   - regenerate the `## 🚧 In progress` section (the closed topic disappears
     from it, since its folder is no longer in the active root) and the
     `**Updated**` date.
   If `RECAP.md` does not exist, create it from the template described in the
   `/topics:recap` skill; the procedure for regenerating *In progress* is the
   one in that same skill.

6. **Confirm**: show the new path of the archived topic and the achievement
   added to the shareable `RECAP.md`.
