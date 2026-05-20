---
name: list
description: List active topics as items — title, quick description, status and progress of each
argument-hint: [status to filter (optional): in-progress / blocked / done]
allowed-tools: Read, Glob, Grep, Bash(echo *), Bash(ls *)
---

# List Topics

Gives an overview of the work topics currently in flight.

**Topics root**: resolve it by running `echo "${TOPICS_ROOT:-$HOME/topics}"` —
it is `$TOPICS_ROOT` if that environment variable is set, otherwise `~/topics/`.
One folder per topic, with a `CONTEXT.md` inside. In the steps below, `<root>`
means this resolved path.

## Instructions

1. **List the folders** under `<root>`, excluding `_archive/` and any file
   (e.g. `README.md`, `RECAP.md`). If the root is empty or missing, say no
   topic exists and suggest `/topics:new`.

2. **Read each topic's `CONTEXT.md`** and extract:
   - the **readable title** (the `# Topic: ...` line)
   - the **slug** (the folder name)
   - the **Status** (`in-progress` / `blocked` / `done`)
   - the **Updated** date
   - a **quick description** (one sentence summarizing the *Problem* section)
   - the **progress**: number of *Next Steps* checked vs total, and the next
     open step

3. **Filter**: if `$ARGUMENTS` contains a status, keep only matching topics.
   Otherwise, list all active topics.

4. **Display** a list of items, sorted by status (`blocked` then `in-progress`),
   then by descending update date. For each topic:

   ```
   - **<title>** (`<slug>`) — <status emoji> <status> · updated <date>
     <quick description>
     Progress: <n>/<total> next steps · next: <next open step>
   ```

   Status emojis: 🟢 `in-progress`, 🔴 `blocked`, ✅ `done`.

5. **Close** with a total count (`X active topics, Y of them blocked`) and a
   reminder of the useful commands: `/topics:load <slug>` to resume,
   `/topics:new` to start, `/topics:close <slug>` to archive.
