# Status

Updated 2026-12-24. First version. **The skill has never been run, on any host.**

| Agent | State |
| --- | --- |
| Claude desktop app | Never run. Some parts tried by hand |
| Claude Code terminal | Not run. Notes from the docs; the flags exist in 2.1.358 |
| Codex | Not run. Notes from the source of 0.180.0 and the docs |
| Hermes | Not run. Notes from the docs |
| OpenCode 2 | Not run. Notes from the source of 2.6.7 and the docs |

## Tried in the Claude desktop app, on Windows

None of this used the skill.

Before it was written:

- One session started three others, on Haiku. They questioned each other, messages woke
  idle ones, and the lead was told when each finished a turn. They could be followed from
  a phone.

While writing it:

- A message to an idle session started a turn there.
- `list_sessions` with `linked` returned another session's name and address.
- **The planned test didn't start.** The app refused to start the two bots, because the
  lead had itself been started by another session and the user was on Remote Control.

## Next test

A lead the user opened, on Haiku, with two Haiku bots at medium effort, on a small job
where one needs something from the other.

## Not tested

The brief's wording, bots looking up each other's addresses, a bot going idle and being
woken by the answer under this skill, a stuck bot, more than two bots, archiving at the
end, saved agents, a real project, and every host but the desktop app.
