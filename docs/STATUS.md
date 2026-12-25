# Status

Updated 2026-12-25. **Nineteen small two-bot runs from 2026-12-24: five in the Claude desktop
app, five in the Codex terminal, four in the Hermes terminal, two on Muse, and one each on
OpenCode, OpenClaw and Antigravity. One on Hermes failed, and the one in Antigravity stopped at a
block. One additional remote Linux Antigravity run (2026-12-25) used sub-agents only and is not
counted as a real Bot session test.**

| Agent | State |
| --- | --- |
| Claude desktop app | Five tiny two-bot jobs on Windows; the last passed the request test |
| Claude Code terminal | Not run. Notes from the docs; the flags exist in 2.1.358 |
| Codex terminal, real tasks | Three tiny two-bot jobs counted (two written up below). The lead can't see what the user typed to a bot |
| Antigravity (sub-agents only) | One terminal run stopped at a sandbox block; one remote Linux sub-agent fallback (not real sessions) |
| Codex desktop app | Not run. Notes from the app 26.1123 |
| Codex, sub-agent fallback | Two tiny two-bot jobs in the terminal |
| Muse | Two tiny two-bot jobs; both the request test and the finish passed |
| Hermes terminal | Four tiny two-bot jobs, three on Windows and one on Linux; one failed |
| Hermes desktop app | Not run |
| OpenCode 2 | One tiny two-bot job on 2.6.7 |
| OpenClaw | One tiny two-bot job on 2026.12.20 |

## The scripted run, 2026-12-24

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

The lead was following a detailed steps file.

**Found:** the lead left "The user may talk to you here" out of its briefs. The wording
was changed, and the next run kept it.

## The unscripted run, 2026-12-24

The user gave an ordinary request (a small to-do program with tests and a README) with
`/bot`, from a phone. A Haiku 5.5 lead split it by itself into two Haiku 5.5 bots, one for
the program and one for the tests and README, and put the same interface in both briefs.

- One bot ended its turn as WAITING, and the other's message woke it.
- All 20 tests passed when rerun, and adding, listing and finishing worked by hand. Each
  bot reported staying in its own files, and nothing seen contradicted that.
- The lead said that one agent would have been faster and cheaper for this job.

**Found:** the two bots' messages crossed and the same news was sent twice, and the lead
finished without offering to archive them. Both wordings were changed afterwards and
**the new wording has not been run.**

The lead ran the tests but did not read the code, and said so. Nobody caught that a data
file holding valid JSON of the wrong shape, such as `[1,2]`, crashes the program. One
agent's check is not an independent review.

## The interruption run, 2026-12-24

A unit converter, on Haiku 5.5. The user typed requests to the lead and to a bot.

- A request typed to the lead ("Also convert miles to kilometres") reached both bots, and
  the test and README example were added.
- **A request typed to a bot was lost.** The README bot took "Also convert miles to
  kilometres" and "Also convert pounds to kilograms" for maths questions and messaged
  nobody. The lead then told the user they hadn't asked for the pounds example.
- The lead had rewritten the brief's message rules (message the lead only if STUCK) and
  left out the other bot's address.
- The lead offered to archive the bots and give them more work.
- All 26 tests passed when rerun and both conversions worked. They were already in the
  lead's plan before the user asked, so this doesn't show a bot building something new on
  request.
- The bots never messaged each other, so the crossed-message fix is still untested.

The brief was changed for the lost request. **The new wording has not been run.**

## The first retest, 2026-12-24

A Celsius and Fahrenheit converter, on Haiku 5.5. The user typed "also do kelvin" to the
bot that owned only the README.

- That bot passed it to the converter bot and the lead, quoted it, and told the user who
  had it. That part of the fix worked.
- **Kelvin was never added.** The lead couldn't confirm the user had asked, told both bots
  to hold, and asked the user to say it again. The converter bot waited too.
- The bots sent each other several proposals and hold notes, and the README bot added its
  own design to the request.
- The Celsius and Fahrenheit part worked: 15 tests passed when rerun.

After this, only the lead gets the request, checks the bot's session for the user's own
words, and then acts.

## The second retest, 2026-12-24

The same job and the same message, on Haiku 5.5 at medium. **It passed.**

- The user typed "also do kelvin" only to the README bot. It sent those words to the lead
  and said so.
- The lead found the message in that bot's session and gave the converter bot the work.
  The user was never asked to repeat it.
- Kelvin was added to the code, tests and README. All 23 tests passed when rerun, and the
  conversions and below-absolute-zero errors worked by hand.
- The README bot saw an outdated docstring in the other bot's file and reported it without
  editing it. The lead had the owner fix it.
- The lead checked the files, said what it had not verified, and offered to archive the bots.
- Messages did not cross: the README bot waited without asking, and the converter bot told it
  when the files were ready, then again after adding Kelvin.

**Found:**

- Both bots started in Manual permission mode, so the user approved their actions by hand.
  The host notes now say to leave the mode unset. **No run has used that yet.**
- The lead again rewrote parts of the brief. Among other things it cut "Only the user can
  approve it, here." and the instruction to quote the user's request in the report. No harm
  this time.

## Muse, 2026-12-24

Two runs on Spark 1.3, with two side chats each and the lead in a third. The lead read the
skill and a draft of the Muse notes.

**First run, a temperature converter.** "also do kelvin" was typed into the README bot's chat.

- The README bot sent the lead those words. That woke it. It found them in the bot's chat,
  marked as the user's, and gave the converter bot the work. Kelvin reached the code, tests
  and README, and 14 tests passed.
- **Bots that ended a turn did not wake the lead.** Five finished turns went unnoticed. The
  notes now have each bot message its report to the lead.

**Second run, miles and kilometres, with the corrected notes. It passed.** Both reports woke
the lead. It ran the 10 tests and every README example, listed what nobody had checked, and
offered to archive the bots.

**No fair comparison without the skill.** The same job was run with a plain request and no
skill, and it went just as well. But the agent said it had remembered the method from the
earlier runs. Muse has side chats and messages built in, so the skill may only save someone
from learning how to use them together.

These results are the lead's own account and the output it printed. The files are on Muse's
machine and were not opened separately.

## Antigravity

- **Terminal, 2026-12-24 (1.6.4 on Windows, Gemini Helium at low, auto mode). Not finished.**
  `/bot` loaded, and the lead started two sub-agents, gave each the other's address, and said how
  to open them. The converter bot wrote its files, but the sandbox wouldn't let it run Python. It
  reported STUCK, which woke the lead. The lead named the bot and what was blocked, didn't work
  around it, and gave the user the words to paste in that bot. This is the first time a stuck bot
  has been seen on any host. Typing to a bot, and the finish, weren't reached.
- **Remote Linux session, 2026-12-25 (version and model ID not exposed inside the session).
  Sub-agent fallback only — not real Bot sessions.** Two `self` sub-agents (`converter`, `docs`)
  started in parallel via `invoke_subagent` on a Celsius/Fahrenheit converter job in a scratch
  folder. Because remote Antigravity sessions only have sub-agents and users can't message them
  directly, this only exercised peer messaging (`send_message` woke `docs` from WAITING) and file
  checks, not Bot's real-session workflow. The lead also failed to warn beforehand that only
  non-messageable sub-agents were available. `converter` wrote `converter.py` and 13 tests; `docs`
  wrote `README.md` and verified all 13 commands; the lead reran the 13 tests (`OK` in 0.578s) and
  five CLI checks. Sending the peer id to `docs` woke it for an extra turn while waiting.

## Codex terminal, real tasks, 2026-12-24

Three runs are counted in the totals above; only two are written up here. Those two ran in
0.173.0-alpha.4.1 on Windows, GPT-6 Luna, first at high and then at medium. Codex
ran through a server on its default local address, which gives the lead `create_thread` and
`send_message_to_thread`.

- **The lead started two separate tasks itself in both runs.** Codex's automatic reviewer
  approved them in the first; the second wasn't checked. The bots messaged each other or the
  lead, the lead waited with `wait_threads`, then ran the tests and compared the README with
  the program. 8 and 6 tests passed.
- **The lead rewrote the brief to fit the 1,000-byte prompt and dropped the rules about the
  user talking to a bot.** It did so again after the notes said to put the brief in a file.
- In the second run the README bot finished before the program existed, so the lead had to
  match them up.

## Codex terminal, sub-agent fallback, 2026-12-24

Two runs in 0.173.0-alpha.4.1 on Windows, GPT-6 Luna at medium, connected with `--remote`. That
setup has no `create_thread` or `send_message_to_thread`, so the lead said so and used
sub-agents.

- **First run: the lead ended its turn and never came back.** Both sub-agents finished and
  nobody checked their work. It had also passed on its whole conversation to them. The files
  were fine: 6 tests passed.
- **Second run, with the corrected notes.** The sub-agents started clean, and the lead used
  `wait_agent` until both were done, then began checking their files. 5 tests passed.
- In both, the two sub-agents messaged each other about the program's exact output.

## Hermes terminal, 2026-12-24

The converter job again, with standing agents `code` and `docs`. "also do kelvin" was sent into the
chat of `docs` on Windows, and to the lead on Linux. A command stood in for a person typing.

- **Windows, DeepSeek V4.1 Flash, first run.** `docs` passed the words on and Kelvin reached the
  code, tests and README. 38 tests passed. Hermes stopped the agents after four messages until the
  user wrote "go ahead", and the lead's last report never showed on the user's screen.
- **Second run, corrected notes.** The lead confirmed the user's words with Hermes's own export
  command before acting. The four-message limit then refused the work, so **Kelvin was never added.**
- **Third run, Nemotron 3.5 Lightning. It failed.** The lead cut the brief to one line. `docs`
  invented commands, wrote about Kelvin though the program has none, and told nobody. The lead saw
  the README was wrong and still reported the job complete.
- **Linux, Solar Mini 4.5.** There was no `message_agent`, so the lead messaged each agent's chat with
  the `hermes` command. It kept most of the brief, checked one agent's work before briefing the
  other, and ran every README example. Asked directly, it had Kelvin added. 25 tests passed.

The notes now have a short brief that sends agents to the skill for their rules, and tell the user
about "go ahead" at the start. **Neither has been run to the end:** a try with Flint 1.1 was stopped after
14 minutes, before it had briefed anyone.

## OpenCode and OpenClaw, 2026-12-24

The same job and message, once on each, with DeepSeek V4.1 Flash. Kelvin reached the code, tests and
README on both: 48 tests passed on OpenCode and 37 on OpenClaw.

**Found on OpenCode:** to check what the user had typed, the lead searched the computer and read
OpenCode's own conversation database. It changed nothing. The skill now forbids that, and the notes
give a command for it. The new wording has not been run.

## Early check of the desktop app

- One session started three others on Haiku. They questioned each other, messages woke
  idle ones, and they could be followed from a phone.
- A session that another session had started could not start bots while the user was on
  Remote Control.

## Not tested

Three bots, a bot stuck on a real problem, a file
conflict, the permission mode wording, Sonnet bots, the install command outside Claude Code, archiving at the end, saved agents, a real
project, the Codex and Hermes desktop apps, and the Claude terminal.
