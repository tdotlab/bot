# Bot

`/bot` starts a few other agents as real sessions you can open, read and talk to. Your
session is the lead: it tells each one who the others are and which files it owns, passes
news between them, checks their work, and tells you when one is done or stuck.

It is for people who already run three or four sessions side by side and carry messages
between them by hand.

    /bot One bot on the API, one on the docs. The docs bot needs the final routes.

You get at most three bots unless you ask for more. In Claude they run on Sonnet at medium
effort unless you choose otherwise. Bots stay open until you agree to archive them.

**Early: only nineteen tiny two-bot jobs have been run** (plus one remote Antigravity sub-agent
fallback run that wasn't real sessions). See [what hasn't been tested](#what-hasnt-been-tested).

## Which one do I want?

| | For | Can you open and steer each agent? |
| --- | --- | --- |
| Bot | A few jobs side by side that you want to watch | Yes, that is the point |
| [Swarm](https://github.com/tdotlab/swarm) | A fast burst of parallel work, with a shared board and a verifier | Mostly through the lead |
| [Teamwork](https://github.com/tdotlab/teamwork) | Long, careful projects with independent checkers | Mostly through the lead |

Bot has no independent checker. The lead looks at the work, and that is all.

## Where it works

It is written for the Claude desktop app first, with notes for the Claude Code terminal,
Antigravity, Codex, Hermes, Muse, OpenClaw and OpenCode. [The host notes](skills/bot/references/hosts.md) say what each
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

## What hasn't been tested

Five runs were in the Claude desktop app on Windows with Haiku 5.5, two on Muse, and five in the
Codex terminal: three with separate tasks, two with its sub-agents as a fallback. Four were in the
Hermes terminal, and one failed because a small model ignored the instructions. OpenCode and OpenClaw
had one each. Antigravity only has sub-agents: one terminal run stopped when its sandbox blocked a
bot, and one extra remote Linux sub-agent fallback run wasn't real sessions (direct typing to
sub-agents isn't supported remotely). Each was two agents and a toy job. Not tested:

- three bots, getting a stuck bot going again, or two bots wanting one file
- any job bigger than a toy
- Sonnet bots, which are the default
- the Codex desktop app, or typing to a bot in Codex by hand
- whether it beats a plain request on Muse, which already has chats that message each other
- the Claude Code terminal, the Hermes desktop app, or any agent not named above
- the install command below, outside Claude Code
- the latest wording that keeps bots in your permission mode. In the last run they started
  in Manual mode and the user had to approve their actions by hand.

A lead also doesn't always copy the brief as written. Details are in
[docs/STATUS.md](docs/STATUS.md).

## Install

Claude Code, Codex, OpenCode and [others](https://github.com/vercel-labs/skills):

```sh
npx skills add tdotlab/bot -g
```

Hermes: clone [the repo](https://github.com/tdotlab/bot) and add the full path of its
`skills` folder to `skills.external_dirs` in `~/.hermes/config.yaml`.

Then start a new session.
