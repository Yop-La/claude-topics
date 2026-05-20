---
name: new
description: Start a new topic (project, task, investigation) from free-form context — creates a dedicated folder and its CONTEXT.md
argument-hint: [description / context of the topic]
allowed-tools: Read, Write, Glob, Bash(echo *), Bash(ls *), Bash(mkdir *), Bash(pwd), Bash(git -C * branch --show-current), Bash(git -C * status)
---

# New Topic

Starts a new unit of work in the topics root.

**Topics root**: resolve it by running `echo "${TOPICS_ROOT:-$HOME/topics}"` —
it is `$TOPICS_ROOT` if that environment variable is set, otherwise `~/topics/`.
One folder per topic, shared across all your projects. In the steps below,
`<root>` means this resolved path.

## Instructions

1. **Get the context**: use `$ARGUMENTS` as the topic description.
   If no argument is provided, ask the user to describe the topic:
   the problem to solve, the goal, the repos potentially involved.

2. **Propose a slug**: derive a short kebab-case name (lowercase, hyphens)
   from the context. Present it to the user and have them confirm or adjust it.

3. **Check for collisions**: if `<root>/<slug>/` already exists,
   propose another slug or suggest `/topics:load <slug>`.

4. **Create the folder**: `mkdir -p <root>/<slug>/`.

5. **Detect the repos involved**: if the context mentions repos, or if the
   current directory is a git repo, get their branch
   (`git -C <repo> branch --show-current`) to pre-fill the dedicated section.

6. **Write `<root>/<slug>/CONTEXT.md`** from this template, filling in
   **Problem**, **Repos & branches involved** and **Next Steps** as best you
   can from the provided context:

```markdown
# Topic: <readable title>

**Created**: <today's date>
**Updated**: <today's date>
**Status**: in-progress

## Repos & branches involved
- `<absolute path of the repo>` — branch `<branch>` — <role in the topic>

## Problem
<what we are trying to solve / the goal, derived from the provided context>

## Work done
- (nothing yet)

## Next Steps
- [ ] <first step(s) inferred from the context>

## Notes
<decisions, constraints, important context>

## Key files
- (to be filled in — absolute paths, cross-repo)
```

7. **Confirm**: show the path of the created folder and invite the user to drop
   any file useful to the topic in it. Remind them they can run `/topics:save`
   to checkpoint progress and `/topics:load <slug>` to resume.
