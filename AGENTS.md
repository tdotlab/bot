# Bot

- `skills/bot/SKILL.md` is the process and stays free of host-specific tool names. Those
  go in `references/hosts.md`.
- The reason it exists: the user can open, read and steer every agent. Don't add anything
  that hides them. Boards and verifiers belong in Swarm, briefs to approve and independent
  checkers in Teamwork.
- Keep it short. The lead reads all of it, and every bot pays for the brief.
- No script, server or CLI unless something needed can't be done without one. Record why
  in `docs/DECISIONS.md`.
- Say what a host can't do. Mark anything not run as not run.
- Check current docs or source before changing a host's notes, and name the version.
- Test with a small, cheap model (with Claude: Haiku), for the lead and the bots. The skill
  has to work there.
- `docs/STATUS.md` holds what was really run, on which agent and model.
- This repo is meant to be public. Keep names, accounts, session ids and machine paths out.
