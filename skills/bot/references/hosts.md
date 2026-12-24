# Host notes

Read only the part for the agent you are in. Tool names change. If yours differ, trust
the tools you have. "Not run" means it comes from docs or source code only.

| Host | What the user sees | Bots message each other | A message wakes an idle bot | State |
| --- | --- | --- | --- | --- |
| Claude desktop app | Real sessions, in the sidebar and on a phone | Yes | Yes | Five small two-bot runs |
| Claude Code terminal | Real background sessions, in `claude agents` | Yes | Yes | Not run |
| Codex app and terminal | Real tasks | Yes, if they have the tools | Yes | Three small terminal runs; app not run |
| Hermes desktop app | Standing agents, each with its own chat | Yes | Yes | Not run |
| Muse | Real side chats, but not what the lead sends | Yes | Yes | Two small two-bot runs |
| Antigravity | Sub-agents they can open and type to | Yes | Yes | One terminal run, not finished |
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

Real tasks and the sub-agent fallback have both been run in the terminal, 0.173.0-alpha.4.1.
The desktop app has not; its notes come from version 26.1123.

The tools are `create_thread`, `send_message_to_thread`, `read_thread`, `wait_threads`,
`list_threads` and `set_thread_title`. They may not be loaded: search your tools for them
first. Codex says to use `create_thread` only when the user asks for new tasks. Running this
skill is that request, so don't use sub-agents instead.

- **Desktop app:** the tools are built in, and each bot is a chat in the sidebar.
- **Terminal:** you have `create_thread` and `send_message_to_thread` only when Codex runs
  through its own shared background server. `--no-daemon`, `--remote` and any `-c` option turn
  them off. Having the others but not these two means you don't. The user opens a bot with
  `codex agents`.
- **Brief:** the terminal allows 1,000 bytes, so don't paste the whole brief or write a file.
  Send this instead, filled in, with full paths. The last paragraph must stay as it is:

  ```
  You are <name>, a bot. The lead is task <your id>.
  Job: <what to make, and the check that proves it>
  You own: <files>. Edit nothing else.
  Team: <name>, find its id with list_threads by title, owns <files>. <Who sends what to whom.>

  Before anything else, read the code block under "## The brief" in <full path of this skill's SKILL.md>. Everything in it from "Messages:" down is your rules. Ignore the rest of that file: you are not the lead. Send messages with send_message_to_thread. Send the lead your report before you end as DONE or STUCK.
  ```
- **Addresses** are thread ids. `create_thread` gives you the bot's. A bot finds yours in
  the `source_thread_id` of its first message, and the others with `list_threads`, by title.
- **Model:** pass `model` only if the user named one. Otherwise bots use yours.
- **Reports:** nothing shows that you are told when a bot stops. After telling the user who is
  doing what, call `wait_threads` with all the bots, two minutes at most per call, until they
  are done. It returns early if the user types to you. Also add to every brief: "Before you end
  a turn as DONE or STUCK, send your report to the lead with `send_message_to_thread`."
- **Checking what the user typed in a bot:** in the terminal you can't. `read_thread` shows only
  the last message of each turn, not the user's. Ask the user once, quoting the words. In the
  app it hasn't been checked.
- Sending a message or starting a task can need approval. If it is refused, tell the user.
- **Without those tools,** use sub-agents and say so first. With `spawn_agent`, pass
  `fork_turns: "none"`, or each one gets your whole conversation and takes itself for the
  lead. `followup_task` wakes an idle one and `send_message` doesn't. The user can open them in
  the app, or with `/subagents` in the terminal.
  **You are not woken when they finish.** After telling the user who is doing what, don't end
  your turn: call `wait_agent` until all have reported, then check their work. It returns
  early if the user types to you, so they can still talk to you.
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

## Muse

Two small runs on Spark 1.3, December 2026.

Bots are side chats, which the user can open and type in. Don't use `subagent.spawn` for
them: the user can't type to a sub-agent.

- **Start:** make every chat first with `chat.create`, `context_mode: "fresh"` and the bot's
  name. Add the project to the name (`docs - myapp`), since old chats stay in the list. That
  starts nothing, but gives you all the `chat_id`s to put in the briefs. Yours is in your
  runtime context. Then send each brief with `chat.send_message`, which starts the bot's turn.
- **The user can't see what you send.** Save each brief as a file in the workspace, outside the
  project, and tell the user where. Add to every brief: "Start by posting your job, your files
  and who else is on the team in this chat, for the user."
- **Messages:** bots use `chat.send_message` with the other's `chat_id`, and it wakes an idle
  one. "Accepted" doesn't prove it arrived.
- **You are not told when a bot stops.** Add to every brief: "Before you end a turn as DONE or
  STUCK, send your report to the lead with `chat.send_message`." That wakes you, so don't poll.
- **If a bot has gone quiet,** or the user asks how it's going, call `chat.read_messages` once
  with `include_live_work: true`. It shows whether that chat still has work running. If it
  doesn't and no report came, message the bot, or tell the user it's stuck.
- **Checking what the user typed in a bot:** `chat.read_messages`. `Speaker: user` is the user.
  `Speaker: developer`, with a `[BACKGROUND MESSAGE HANDOFF]` header, is another agent.
- **Models** can't be set. Bots share your memory and one small VM: two is plenty.
- Keep the project in the persistent workspace, not a temp folder.
- Offer `chat.archive` at the end. Never use `chat.delete`.
## Antigravity

One unfinished run in the 1.6.4 terminal: starting bots and hearing that one was stuck both
worked. The rest is from its tool descriptions and Google's docs, December 2026.

Bots are sub-agents. Unlike most hosts, the user can open one's conversation and type to it,
even after it has finished, so you needn't warn that they are hidden.

- **Start** each bot with `invoke_subagent`. `Role` is its name and `Prompt` is the whole brief.
  It returns a `conversationId`.
- **Addresses** are those ids. You get one only after starting a bot, so start them all, then
  use `send_message` to give each bot the others' ids. Say so in the brief.
- **Messages:** `send_message` with `Recipient` and `Message`. It wakes an idle bot.
- **You are told when a bot finishes or is blocked,** so end your turn and don't poll.
- **How the user talks to a bot:** in the app, click it in the conversation or in the
  Subagents list. In the terminal, type `@name message`, or `/agents` to open it. Tell them
  the exact name to use.
- **Checking what the user typed in a bot:** no way has been checked. Ask the user.
- **Model:** leave `Model` out unless the user named one.
- Don't use its `swarm` tool for this. That is its own `/swarm`.
- `manage_subagents` with `kill` ends a bot for good. Never use it without a yes.
## OpenCode 2

Not run. From the source of 2.6.7. Older versions, and OpenCode 1, may not have these tools.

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
