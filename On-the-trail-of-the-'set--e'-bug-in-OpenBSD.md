[This issue](https://marc.info/?l=openbsd-bugs&m=148076433808537&w=2) seems like a promising gateway drug to get me over my terror at the scope of [the problem we're tackling](https://github.com/akkartik/mu/blob/c76b0066fb/Readme.md), and get me moving again. So I've been spelunking down the sources of `/bin/sh`.

The sources for `/bin/sh` are at `/usr/src/bin/ksh` (which runs in Bourne shell mode if `argv[0]` is called 'sh').

main.c: `set -e` sets `FERREXIT`. `FERREXIT` is checked in `unwind()` to decide on the exit status of a command.

When I instrument all calls to `unwind()` while reproducing the bug, I find that:

* when y0.c is newer than y0.o (everything working correctly), control gets to a call to `unwind(LERROR)` at the end of `execute()` (exec.c)
* when y0.c is older than y0.o (buggy), control instead ends up at a call to `unwind(LEXIT)` at the final call-site in `shell()` (main.c)

In the buggy case, it fails to get to `unwind(LEXIT)` because `*xerrok` is 1.