# Status

Updated 2026-12-24. **One small run has passed, in the Claude desktop app.**

| Agent | State |
| --- | --- |
| Claude desktop app | One tiny two-bot job passed, on Windows |
| Claude Code terminal | Not run. Notes from the docs; the flags exist in 2.1.358 |
| Codex | Not run. Notes from the source of 0.180.0 and the docs |
| Hermes | Not run. Notes from the docs |
| OpenCode 2 | Not run. Notes from the source of 2.6.7 and the docs |

## The two-bot run, 2026-12-24

The user opened the lead session from a phone (Remote Control), on Haiku 5.5 at high
effort. It started two bots on Haiku 5.5 at medium. One invented a small file format and
wrote five scores; the other wrote a script that totals them.

- Both bots started, and `reader` found the other's address with `list_sessions`.
- `reader` asked one question and ended its turn. The answer started a new turn: a real
  wake of an idle bot.
- `format` was still busy when the question arrived. It was queued and started a turn
  afterwards, which shows delivery, not waking.
- Two messages between the bots, no chatter. Each stayed in its own file.
- The script printed the right total. It took under a minute from the bots starting to the
  last report.

**What this doesn't show:** it was one tiny job, and the lead was following a detailed
steps file. It doesn't show that Haiku can split an ordinary request into bots by itself.

**Found:** the lead left "The user may talk to you here" out of its briefs. The brief's
wording was changed afterwards, and the new wording has not been run.

## Also tried, without the skill

- One session started three others on Haiku. They questioned each other, messages woke
  idle ones, and they could be followed from a phone.
- A session that another session had started could not start bots while the user was on
  Remote Control.

## Not tested

A lead splitting a normal request unaided, three bots, a stuck or blocked bot, a file
conflict, a user talking to a bot mid-job, archiving at the end, saved agents, a real
project, and every host but the desktop app.
