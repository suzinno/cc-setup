# Personal global instructions (all projects)

## Long-running / background commands
- One job, one run. Never launch a second copy of a command (tests, builds, servers) to "get output faster" — if it's silent, it's usually working or blocked, not gone. Inspect with `ps` before relaunching; a duplicate can deadlock a shared resource (e.g. a single test DB).
- Trust the harness completion notification over `sleep`/Monitor polling. Polling re-reads the whole conversation each turn; a ~5-min wait also busts the prompt cache, so it's the most expensive way to wait.
- Don't pipe a command whose exit status matters through `tail`/`grep` — the pipe reports the last stage's exit code, not the command's. Use `set -o pipefail`, or write output to a file and record `EXIT=$?` separately.
- Treat "no output" as "investigate the process table," not "it's just slow." A hang and a slow job look identical through a silent, buffered pipe.
- If you must write a wait-loop instead of trusting the notification, bound it and wait on the process, not on output text — `wait $pid` / `kill -0 $pid` / `timeout N`, never `until grep <sentinel>; do sleep; done`. A sentinel word the run may never print (it succeeds with different output) leaves the loop spinning for hours after the work is done.

## Verifying that something works (any harness, not just tests)
Applies to anything whose output you'll act on: a test, a bash wrapper, a drift check, a one-off audit script, a grep that classifies. The harness is the only thing between you and a confident wrong answer, so it gets *more* scrutiny than the code it checks, not less. (Generalises the pipe rule above.)
- **Feed it a known-pass and a known-fail before you trust it.** Two inputs, ten seconds. If it can't report the failure, every result it gives is noise. Skipping this is how a harness confirms whatever you already expected.
- **Three states, never two: pass / fail / could-not-run.** A classifier with no explicit "couldn't run" branch folds tool-errored, tool-never-ran, and mutation-didn't-take into whichever branch you wrote first — always toward your hypothesis. A DB-not-migrated error is not a "detection."
- **Decide on exit status, not on text.** If you must parse output, assert the *expected failure message*; never treat absence of the success string as failure.
- **The last line of a multi-command block is what gets judged** — pipe or not. `run > log; tail log` reports `tail`. Capture status on the command's own line (`run > log 2>&1; EXIT=$?`) and exit with it.
- **Change one variable, and confirm the change took.** Mutating two things, or editing the wrong copy / a file the tool ignores, yields a clean but false verdict.
