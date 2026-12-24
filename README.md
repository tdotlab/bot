# Bot

`/bot` starts a few other agents as real sessions you can open, read and talk to. Your
session is the lead: it tells each one who the others are and which files it owns, passes
news between them, checks their work, and tells you when one is done or stuck.

It is for people who already run three or four sessions side by side and carry messages
between them by hand.

    /bot One bot on the API, one on the docs. The docs bot needs the final routes.

You get at most three bots unless you ask for more. In Claude they run on Sonnet at medium
effort unless you choose otherwise. Bots stay open until you agree to archive them.

**Early: only three tiny two-bot jobs have been run.** See [docs/STATUS.md](docs/STATUS.md).

## Which one do I want?

| | For | Can you open and steer each agent? |
| --- | --- | --- |
| Bot | A few jobs side by side that you want to watch | Yes, that is the point |
| [Swarm](https://github.com/tdotlab/swarm) | A fast burst of parallel work, with a shared board and a verifier | Mostly through the lead |
| [Teamwork](https://github.com/tdotlab/teamwork) | Long, careful projects with independent checkers | Mostly through the lead |

Bot has no independent checker. The lead looks at the work, and that is all.

## Where it works

It is written for the Claude desktop app first, with notes for the Claude Code terminal,
Codex, Hermes and OpenCode. [The host notes](skills/bot/references/hosts.md) say what each
one can't do.

**In the Claude desktop app, run `/bot` in a session you opened yourself.** If another
session started yours and you are on your phone (Remote Control), the app can refuse to
start the bots. A session you opened yourself works from the phone too.

**On a phone,** `/bot` may not be recognised as a command until the session has started.
Send "hi" first, then `/bot`. Seen in the Claude mobile app; the cause isn't known.

**You approve for each bot.** If a bot's action is blocked, the lead can't approve it.
Answer in that bot's own session.

It is plain Markdown, with no script or server. Every bot is a full session, so it uses
many more tokens than one agent.

## Install

Put `skills/bot` where your agent looks for skills:

- **Claude:** `~/.claude/skills/bot`
- **Hermes:** add the full path of this repo's `skills` folder to `skills.external_dirs`
  in the config
- **Others:** your agent's own skills folder

Then start a new session.
