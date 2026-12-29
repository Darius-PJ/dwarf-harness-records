# Ticket 168: the project manager's amendments to the ruling

1. **Numbers and `/restore` (replaces the ruling's P4 from "Do not print an additional durable sequence" and its whole "Restore ambiguity" part).** `/restore @N` has never used a window's message number: it uses the durable number that a command's or change's own sentence shows (`terminal/changes.go:28`). So:
   - A shared sentence keeps the durable number the live window prints (`Command @635 exited 4 …`), and `/restore @635`, `/changes @635` and `/output @635` work as today. The row's own `@N` in front is the window's next message number, for `/cause`, `/output` and `/details`.
   - **No probe:** `FolderChanges.ProbeSequence`, `FolderChangesResult.RestoreCoordinate` and every change to `internal/core/agents/folder_history.go` and the folder protocol are dropped.
   - One guard in the terminal: if N in `/restore @N` is a message number this window gave a plain timeline row, and that row's own durable command or change number isn't N, nothing is sent: `@N is a message in this window, not a change. To put something back, use the number in "/changes".` The window keeps the first and last number it gave to timeline rows, so that a number it has since forgotten is refused too. The ruling's four restore sentences go; this one replaces them.
2. **Size.** The ruling's member table is the ceiling, not a list to fill: S1 adds a member only when a row of the table needs it, and says in its yield which ones it left out.
3. **Safety first where evidence is thin.** Where the ruling asks for a notice of its own for a rare kind and the live window has no sentence for it, the "can't summarize" notice is enough, except for refusals, held money, unknown outcomes, cut-off work and withheld content.

## After reading S2's transcripts (2026-12-29): what the owner should see

The goal is that somebody who has never heard of a ledger understands each line. These overrule the ruling's P5 and its row table where they differ; D205's rule stays: refusals, held money after an unknown outcome, unknown outcomes, cut-off work and withheld content always have a row.

4. **Nothing twice.** A tool result that only repeats the recorded ordinary end of its own command, folder change or service action is counted, not shown; that end always has its own row. If the outcome is unknown, refused, failed remotely or withheld, both stay, the second in one short line: `Scout was told that the outcome is unknown.`
5. **Counted always:** `command_returning` (the command's end says what came back) and a normal reservation, provided that every reservation is later followed by a recorded result, release or unknown outcome, also after a killed host. If there is a case where a hold stays without any later record, the reservation is shown there.
6. **One record, one entry.** Rows of the same record on one page are printed as one entry under one number, main sentence first, then its parts indented, the advice once. A refused landing reads: `NOT LANDED: a required test failed: StarterTest.test_answer_is_42 (check unit).`, then where its output is, then what to do next, as the live window does.
7. **No missing-name prefix.** A row whose names are withheld or unknown starts with `DwarfHarness:`.
8. **Leave out what isn't known** in an ordinary ending: `finished, 1 model call. Costs: /spend.` instead of "time unknown, cost unknown".
9. **What he did, plainly:** `You wrote a message.`, `You asked to land this change.`, `You asked to cancel the landing.`, `You asked to stop this turn.` These are true as soon as the request is recorded.
10. **Local time,** `Dec 28 15:52:41`, the year only when it isn't the current one, and one line at the page's end: `Times are local (EST).` with the computer's own zone. `from` and `until` keep their meaning; the help says how to write a local time there.
11. **A count of zero isn't printed.** The footer's sentence: `3 bookkeeping rows aren't shown. /timeline details shows them.`
