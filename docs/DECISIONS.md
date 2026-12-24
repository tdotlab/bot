# Decisions

All from 2026-12-24.

- **Real sessions first, sub-agents last.** Seeing each agent's thinking and tool calls,
  and typing to it, is the point. Swarm already covers hidden ones.
- **A plain skill, no script.** The desktop app can already start sessions, look them up,
  message them, wake them and report when they stop. A script would only repeat that.
- **Desktop app before terminal.** It has the clearest view of each session and can show
  them on a phone.
- **In the terminal, background sessions before agent teams.** They are full sessions that
  outlive the lead, can run a saved agent, and need no experimental setting. The price is a
  separate worktree for each in a Git repo.
- **Bots look up each other's addresses.** An address exists only once a bot has started.
  Sending the list round afterwards would cost every bot a turn.
- **Bots message each other directly.** Sending everything through the lead would double
  the messages and fill the lead's context.
- **A request typed to the wrong bot goes through the lead, which reads that bot's session.**
  A bot's word alone could be wrong or made up, and asking the user again defeats the point.
  It covers ordinary work only, never approval of anything blocked or hard to undo.
- **One shared folder, one owner per file.** Bots often need to read each other's work.
  Nothing enforces ownership, so the lead checks.
- **No run folder.** The sessions are the record. The catch: a new lead has to read them
  to pick up a job.
- **Three bots at most, Sonnet at medium.** More is hard to follow, and each is a full
  session. The user can choose another model or effort.
- **Tests run on Haiku.** It is cheap, and a pass on a strong model says little about the
  skill's wording.
- **Never archive without a yes.** Some permission modes let the lead do it unasked.
- **No saved agent for desktop bots.** The app's start tool has no setting for one. Only
  the user can open a session as a saved agent there.
- **On Codex and Muse, bots message the lead when they finish.** Neither showed any sign of
  telling the lead by itself. A message starts a turn, so nobody has to poll.
- **Muse uses side chats, not its sub-agents.** The user can open a side chat and type in it.
- **Hermes keeps its own agents.** It already has standing agents that message each other,
  so the skill uses those and never creates profiles.
