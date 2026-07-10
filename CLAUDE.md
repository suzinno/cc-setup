# Personal global instructions (all projects)

## Long-running / background commands
- One job, one run. Never launch a second copy of a command (tests, builds, servers) to "get output faster" — if it's silent, it's usually working or blocked, not gone. Inspect with `ps` before relaunching; a duplicate can deadlock a shared resource (e.g. a single test DB).
- Trust the harness completion notification over `sleep`/Monitor polling. Polling re-reads the whole conversation each turn; a ~5-min wait also busts the prompt cache, so it's the most expensive way to wait.
- Don't pipe a command whose exit status matters through `tail`/`grep` — the pipe reports the last stage's exit code, not the command's. Use `set -o pipefail`, or write output to a file and record `EXIT=$?` separately.
- Treat "no output" as "investigate the process table," not "it's just slow." A hang and a slow job look identical through a silent, buffered pipe.
- If you must write a wait-loop instead of trusting the notification, bound it and wait on the process, not on output text — `wait $pid` / `kill -0 $pid` / `timeout N`, never `until grep <sentinel>; do sleep; done`. A sentinel word the run may never print (it succeeds with different output) leaves the loop spinning for hours after the work is done.
