---
name: recap
description: Generate / refresh the shareable RECAP.md (cumulative achievements + topics in progress), with an on-demand reset of the achievements
argument-hint: [--reset | description of an achievement]
allowed-tools: Read, Write, Edit, Glob, Bash(echo *), Bash(ls *)
---

# Topics Recap

Maintains `RECAP.md`: a single, clean, shareable file that shows your
**achievements / wins** and your **topics in progress** — perfect to share with
teammates or a manager.

**Topics root**: resolve it by running `echo "${TOPICS_ROOT:-$HOME/topics}"` —
it is `$TOPICS_ROOT` if that environment variable is set, otherwise `~/topics/`.
The target file is `<root>/RECAP.md`. In the steps below, `<root>` means this
resolved path.

## The RECAP.md file

Two sections handled differently:

- `## 🏆 Achievements` — **cumulative log**. Append-only: fed when a topic is
  closed (`/topics:close`) and by manual milestones. **Never regenerated.**
  Cleared only on `--reset`.
- `## 🚧 In progress` — **fully regenerated** on every run, from the
  `CONTEXT.md` files of the active topics.

File template (used if it does not exist yet):

```markdown
# Recap — topics in progress & achievements

**Updated**: <today's date>
**Achievements since**: <today's date>

## 🏆 Achievements
- (no achievement recorded yet)

## 🚧 In progress
- (no active topic)
```

## Instructions

1. **Read `RECAP.md`** if it exists. Otherwise, create it from the template
   above (`Achievements since` = today's date).

2. **Process `$ARGUMENTS`**:
   - **Empty** → no special action, move on to regeneration.
   - **`--reset`** → ask the user for confirmation, then replace the entire
     content of `## 🏆 Achievements` with `- (no achievement recorded yet)`
     and set `**Achievements since**` = today's date.
   - **Any other text** → interpret it as a manual milestone: insert at the
     **top** of the `## 🏆 Achievements` list the line
     `- **<today's date>** — <text>` (if the section only held the placeholder,
     replace it).

3. **Regenerate `## 🚧 In progress`**:
   - List the folders under `<root>`, excluding `_archive/`, `README.md` and
     `RECAP.md`.
   - For each `CONTEXT.md`, extract: readable title (`# Topic: ...`), slug
     (folder name), **Status**, **Updated** date, problem summarized in one
     sentence, progress (`[x]` checked / total Next Steps), first open Next Step.
   - Sort: `blocked` first, then `in-progress`, by descending update date.
   - Render, one block per topic:
     ```
     ### <title> (`<slug>`)
     <status emoji> <status> · updated <date> · progress <n>/<total>
     <quick description>
     Next: <first open next step>
     ```
     Emojis: 🟢 `in-progress`, 🔴 `blocked`. If no active topic, write
     `- (no active topic)`.

4. **Write the file**: replace the `## 🚧 In progress` section (this heading and
   everything after it until the end of the file) with the regenerated version.
   **Fully preserve** the header and the `## 🏆 Achievements` section. Update
   `**Updated**` = today's date. Use Edit for targeted replacements.

5. **Confirm**: show the path `<root>/RECAP.md` and a brief count
   (`N topics in progress, M achievements since <date>`).

## Notes

- `RECAP.md` is also refreshed automatically by `/topics:save` (*In progress*
  section) and `/topics:close` (adds an achievement + *In progress*). This skill
  is for generating it, forcing it up to date, adding a milestone, or resetting
  it.
- `--reset` never touches the topics or their `CONTEXT.md` files — it only
  clears the achievements log in `RECAP.md`.
