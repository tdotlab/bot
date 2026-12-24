# Status

Updated 2026-12-24. **Five small runs in the Claude desktop app. The fifth passed.**

| Agent | State |
| --- | --- |
| Claude desktop app | Five tiny two-bot jobs on Windows; the last passed the request test |
| Claude Code terminal | Not run. Notes from the docs; the flags exist in 2.1.358 |
| Codex | Not run. Notes from the source of 0.180.0 and the docs |
| Hermes | Not run. Notes from the docs |
| OpenCode 2 | Not run. Notes from the source of 2.6.7 and the docs |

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

## Also tried, without the skill

- One session started three others on Haiku. They questioned each other, messages woke
  idle ones, and they could be followed from a phone.
- A session that another session had started could not start bots while the user was on
  Remote Control.

## Not tested

Three bots, a bot stuck on a real problem, a file
conflict, the permission mode wording, Sonnet bots, the install command outside Claude Code, archiving at the end, saved agents, a real
project, and every host but the desktop app.
