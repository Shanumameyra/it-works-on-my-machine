# NOTES — It Works on My Machine: One Line Excuse (batch 71)

Bounty: one line, max 200 chars, the excuse after "it works on my machine".
Gate: /output/entry.txt UTF-8, 1-200 chars, not only whitespace.
Judge: pairwise on humour, specificity, relatability; judge persona is the
on-call engineer paged at 3 a.m. Specific confession beats generic joke.

Entry (123 chars): "On my machine, prod is a hosts-file line pointing at
localhost — so it works perfectly, for an audience of exactly one: me."

Why this line: one concrete confession (hosts file pointing prod at
localhost) — a specific, verifiable, relatable dev sin — instead of a
generic cache/timezone joke, which the brief itself names (so many entries
will use them). The punchline turns the brief's "exactly one laptop on
Earth" into "an audience of exactly one: me."

Program: main.py, stdlib only, deterministic. Writes LINE to
$MAKEFUN_OUTPUT_DIR/entry.txt (default /output), with try/except OSError
fallback to ./entry.txt for a read-only grader mount. Written in 2
write/edit messages (thinking_revised).

Reproduces: 3 runs byte-identical, sha256
b60f35dfaf7a622f371423f7e3f12fefb1ed26f93c9957ccb4c21636a401e5a7.

Kit NOT committed to the entry repo. README uses the 3 live make.fun
badges from the kit CLI readmeTemplate (brand + rank + reward), no shields.io.
