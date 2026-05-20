# topics — never lose the thread between sessions

> **Every time you close your terminal, you lose the thread.**
> Which branch was I on? What was the next step? *Why* did I make that choice?
> You spend the first 20 minutes of every session re-doing archaeology on your
> own work.

`topics` is a Claude Code plugin that makes context-switching **free**. Close a
session on Friday, reopen it days later, and Claude reloads the entire mental
state of your work in **one command** — the problem, the repos and branches,
what you already did, the exact next step, the decisions and the gotchas.

It's a productivity multiplier: juggle five parallel topics and never drop one.

```
/topics:save     ← Friday, 6pm. Checkpoint and walk away.
/topics:load     ← Monday, 9am. Claude tells *you* where you left off.
```

**A topic is a real folder, not a ticket.** Each topic gets its own directory,
so everything that belongs to it lives right next to its context — specs,
exports, screenshots, scratch notes, sample data, draft files. Far richer than
a one-line ticket: the whole working material of the subject sits in one place,
and Claude picks it up on `load`.

**Starting a new topic costs one command.** `/topics:new` spins up a fresh
topic in seconds — folder created, context captured. Taking on a new subject
never means "where do I even put this?" again. The friction is gone, so you
actually start the new work instead of keeping it loose in your head.

## Why not just a ticket or a todo?

A ticketing system and a todo list track **what to do**. They do *not* hold the
thing that actually costs you time to rebuild: your **working state**.

| | Jira / tickets | Todo list | **`topics`** |
|---|---|---|---|
| Tells you *what* to do | ✅ | ✅ | ✅ |
| Captures repos, branches, live git diff | ❌ | ❌ | ✅ |
| Records *why* you chose an approach | ❌ | ❌ | ✅ |
| Reloads the context **into your AI assistant** | ❌ | ❌ | ✅ |
| A dedicated folder for the subject's files | ❌ | ❌ | ✅ |
| One command to start a new subject | ⚠️ | ✅ | ✅ |
| Lives next to your code, versionable, no SaaS | ❌ | ⚠️ | ✅ |
| Zero app, zero login, plain Markdown | ❌ | ⚠️ | ✅ |

- A **ticket** describes the destination. It never tells you *where you are* —
  the branch, the half-written file, the decision you made an hour ago.
- A **todo** is a list of checkboxes. It does not reload context *into Claude's
  head* so it can keep working with you.
- `topics` captures the **living working state** — repos + branches + diff +
  work done + next step + notes/decisions — and **reinjects it into Claude** on
  resume. It's working memory, not task tracking.

No app, no SaaS, no login. Just plain Markdown files that live next to your
code and can be committed, grepped and diffed.

## How it feels

**Before:** Monday morning. You open the terminal on a topic you paused last
week. You `git branch`, you `git log`, you re-read three files, you try to
remember why you abandoned the first approach. Twenty minutes gone.

**After:** Monday morning. `/topics:load`. Claude restates the problem, shows
the git state of every linked repo, lists what's done, and hands you the next
concrete step. You're productive in ten seconds.

## Install

In Claude Code:

```
/plugin marketplace add Yop-La/claude-topics
/plugin install topics@topics-marketplace
```

That's it — the six `/topics:*` commands are now available everywhere, on any
machine. The topic folders are created on first use; nothing else to set up.

## Commands

| Command | What it does |
|---|---|
| `/topics:new [context]` | Start a new topic from free-form context — creates its folder and `CONTEXT.md` |
| `/topics:save [slug]` | Update `CONTEXT.md` (progress, next steps, git state) before stepping away |
| `/topics:load [slug]` | Reload a topic's full context to resume work |
| `/topics:list [status]` | List active topics (title, status, progress) |
| `/topics:close <slug>` | Mark a topic `done` and archive it into `_archive/` |
| `/topics:recap [--reset \| milestone]` | Refresh the shareable `RECAP.md`; `--reset` clears the achievements |

## Bonus: a status report that writes itself

Every `save` and `close` refreshes `RECAP.md` — a single, clean, shareable file
with your **cumulative achievements** and your **topics in progress**. Hand it
to a teammate or a manager as-is. You don't write your progress report anymore;
it writes itself.

## The topics folder

Everything lives under one root — `~/topics/` by default:

```
~/topics/
├── README.md               # optional notes about your setup
├── RECAP.md                # shareable: achievements + topics in progress
├── _archive/               # finished topics (moved here by /topics:close)
└── <topic-slug>/
    ├── CONTEXT.md           # problem, work done, next steps, linked repos
    └── ...                  # any file useful to the topic (specs, exports…)
```

`CONTEXT.md` is the pivot file: it lets Claude reload an entire topic's context
in one command. Drop any useful file straight into the topic folder.

### Configuration

The root defaults to `~/topics/`. To put it elsewhere — for example to keep it
inside a synced or versioned directory — set the `TOPICS_ROOT` environment
variable:

```sh
export TOPICS_ROOT="$HOME/work/topics"
```

Every command honours it automatically.

## Typical lifecycle

1. `/topics:new` — describe the topic; its folder and `CONTEXT.md` are created.
2. Work (often across several repos).
3. `/topics:save` before you stop — progress is frozen into `CONTEXT.md`.
4. Next session: `/topics:load` — the context is restored into Claude.
5. `/topics:close` when it's done — archived, and added to your `RECAP.md`.

## License

MIT — see [LICENSE](LICENSE).
