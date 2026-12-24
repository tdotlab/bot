# Host notes

Read only the part for the agent you are in. Tool names change. If yours differ, trust
the tools you have. "Not run" means it comes from docs or source code only.

| Host | What the user sees | Bots message each other | A message wakes an idle bot | State |
| --- | --- | --- | --- | --- |
| Claude desktop app | Real sessions, in the sidebar and on a phone | Yes | Yes | Four small two-bot runs |
| Claude Code terminal | Real background sessions, in `claude agents` | Yes | Yes | Not run |
| Codex terminal | Real tasks | Yes, if they have the tools | Yes | Not run |
| Hermes desktop app | Standing agents, each with its own chat | Yes | Yes | Not run |
| OpenCode 2 | Real sessions | Yes | Yes | Not run |

## Claude desktop app

You are here if you have `start_session` (`mcp__ccd_session__start_session`). Load it
with `ToolSearch`, along with `SendMessage`, `mcp__ccd_session_mgmt__get_session` and
`mcp__ccd_session_mgmt__list_sessions`.

**Start** each bot with `start_session`:

- `initiation: "user_asked"`, `context: "fresh"`, and the brief as `prompt`.
  `background` is required too: the overall goal, in a sentence or two.
- `name` and `title`: the bot's name.
- `model`: the current Sonnet, by full id. `effort: "medium"`. Neither can be higher than
  your own when you start it. If the user asked for more, tell them.
- `use_worktree: false`, so the bots share your folder and can read each other's files.
  Use `true` only for separate changes in a Git repo. Each bot then has its own copy and
  branch, can't see the others' work, and someone has to merge.
- Start them in the turn where the user asked. The app refuses a start in a turn that a
  bot's message or report began.
- **Lead from a session the user opened.** If another session started yours and the user
  is working from their phone, the app refuses to start any. Tell the user to run `/bot`
  in a session of their own. Don't look for another way in. A session the user opened can
  start bots from the phone.

**Addresses** are session ids, `local_...`. Get yours from `get_session` with `self`. A
bot started earlier can't have the id of one started later, so put this in the brief:
"Look up addresses with `mcp__ccd_session_mgmt__list_sessions` and `{"linked": true}`.
Match on `name`." Start first whoever the others need something from.

**Messages** go through `SendMessage` with the id as `to`. A bot replies by copying the
`from` of the message it got.

**Checking what the user typed in a bot:** call `mcp__ccd_session_mgmt__list_events` with the
bot's id. What the user typed is a `[user]` turn in their own words. Don't count the brief,
a message marked as coming from another session, or an app note, even where one shows as
`[user]`.

**Reports** reach you by themselves when a bot ends a turn. When all have stopped and you
are idle, the app wakes you. Bots can also message you, but only need to when stuck.

**Seeing them:** give the user a link to each: `[name](#local_...)`. For side by side,
offer `mcp__ccd_window__open_session_in`. On a phone they show up in the Claude app if
Remote Control is on for new sessions (Settings, Claude Code). Don't change that setting
yourself.

**Watch for:**

- A blocked action in a bot has to be approved by the user in that bot's session. Link it
  and give the words to paste.
- On a phone, `/bot` may not be recognised in a brand new session. Sending "hi" first
  helps.
- Leave `permission_mode` out of `start_session`, so each bot inherits your mode. Passing
  `"default"` puts a bot in Manual mode, where the user approves its actions by hand. Never
  give a bot a higher mode than yours; that is the user's choice. A message between a
  session that skips permission prompts and one that doesn't is held, and dropped after
  about five minutes, because the app can't show the question.
- `archive_session` may not ask the user in auto mode. Get the yes yourself.
- The official agent teams don't work in the app.

## Claude Code terminal

Not run. Best first:

1. **Background sessions.** Run in the shell, once per bot:

   ```
   claude --bg --name api --model sonnet --effort medium "<brief>"
   ```

   Each is a full session. The user sees them all with `claude agents` and opens one with
   `claude attach <name>`. Address them by name with `SendMessage`, and add
   `notify_when_idle: true` to hear when one stops. In a Git repo each bot moves to its own
   worktree before editing, so they can't see each other's changes and someone has to
   merge. Outside Git they share the folder. They start in the permission mode set in
   the user's settings, not yours.
2. **Agent teams**, if `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` was set before this session
   began. Start each bot with the `Agent` tool and a `name`. The user picks one in the
   panel under the prompt to read it and type to it. Teammates share the folder, and
   aren't restored in a new session. Experimental.
3. **Named sub-agents**, the `Agent` tool with a `name`. They can message each other and
   be woken, but the user can only look in on them from your session. Say so first.

**Checking what the user typed in a bot:** no way has been tried here. Ask the user.

## Saved agents and standing bots (Claude)

A saved agent is a file in `~/.claude/agents/` or a project's `.claude/agents/`.

- **Terminal:** add `--agent <name>` to `claude --bg`. The whole session runs as that agent.
- **Desktop app, by the user:** in a new session, type `@` and pick the agent before the
  first message. Only agents in `~/.claude/agents/` are offered. The session uses the
  model in the picker, not the one in the file.
- **Desktop app, by you:** not possible. `start_session` has no setting for it. The
  nearest thing is a brief that starts "Read `<path>` and take on that role". That passes
  on the instructions, but not the file's model or tool limits. Tell the user.

To keep a standing bot for a project, leave its session open and message it again. It
remembers its work, and any session in the app can find it with `list_sessions`.

## Codex

Not run. From the source of 0.180.0.

- **Terminal:** look for `create_thread`, `send_message_to_thread` and `wait_threads`.
  `create_thread` starts a separate task in your folder, with your settings and an optional
  `model`. Effort can't be set. Prompts and messages are limited to 1,000 bytes, so write
  the brief to a file and send its path.
- Each message carries the sender's task id, so a bot can reply if it has the tools itself.
  It may not. Then have it answer in its own task, use `read_thread`, and pass it on.
- No sign that you are told when a bot stops. `wait_threads` waits up to two minutes
  at a time.
- **Without those tools,** use sub-agents. With `spawn_agent`, pass `fork_turns: "none"`.
  `followup_task` wakes an idle one and `send_message` doesn't. The user can open them in
  the app, or with `/subagents` in the terminal.
- **Phone:** the ChatGPT app can follow a computer that runs the desktop app. Whether
  tasks made in the terminal show up there is unknown.

- **Checking what the user typed in a task:** `read_thread` may show it. Not tried, so unless
  you can clearly see it is the user's own message, ask the user.

## Hermes

Not run. From its docs.

- Hermes has this built in, as standing agents. Each is a profile with its own model,
  memory and one lasting Bot Chat, listed under **Agents** in the desktop app and Webapp.
- They talk with `message_agent(target, message)`. Only a Bot Chat has that tool, so run
  this skill from one. The reply comes back when the other agent finishes its turn.
- Use agents that already exist. Don't create profiles yourself: they are permanent and
  can hold copies of the user's keys. Tell the user to add one with **New agent**.
- One exchange allows four messages between agents (`gateway.bot_loop_guard.max_hops`)
  until the user writes again. An answer to a reply doesn't wake anyone. Keep to one
  question and one answer.
- An agent's model is set in its profile, not per job.
- `delegate_task` children are not bots: they can't message each other.

- **Checking what the user typed to an agent:** no way found. Ask the user.

## OpenCode 2

Not run. From the source of 2.6.7. Older versions may not have these tools.

- In Code Mode, `opencode.session.create` makes an independent session with a `title`,
  `directory`, `agent`, `model` (`provider/model#effort`) and first `prompt`.
  `opencode.session.prompt` messages one by `sessionID`.
- `agent` can be a saved agent, unless it is a sub-agent-only one.
- **You may not be told when a session stops.** Add to the brief: "When you are done or
  stuck, send your report to the lead with `opencode.session.prompt`."
- OpenCode tells the receiver not to reply unless asked. When you want an answer, say so,
  and give the session id to send it to.
- The user can follow along in a browser or the OpenCode app with `opencode pair`.
- Its `subagent` tool is the fallback: children report to you by themselves, but can't
  start or continue each other.

- **Checking what the user typed in a session:** no way has been checked. Ask the user.

## Anything else

It needs three things: starting an agent the user can open, sending a message to a running
one, and knowing when one stops. If the last is missing, bots must message you. If messages
are missing, you carry each one yourself. If you can't read a bot's session, ask the user
before acting on what a bot says they asked. If the user can't open the agents, this skill
adds nothing: say so and suggest another.
