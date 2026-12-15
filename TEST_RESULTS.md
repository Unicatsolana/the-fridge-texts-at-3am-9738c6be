# Test results

Command each time: `python3 main.py /tmp/fridge-test`, then the output
file was checked for exactly one line and at most 160 characters.

## Run 1 — tournament winner as written

```
wrote /tmp/fridge-test/entry.txt (110 chars)
third time tonight you've opened me, stared, and taken nothing. the cheese thinks you're seeing another fridge
PASS single line <=160
```

Improvement 1: the line never said what time it was, and the bounty
is specifically a 3am text. Added the "3am." opener and cut "tonight"
and "and" so the three beats (opened, stared, taken nothing) land
faster.

## Run 2 — after improvement 1

```
wrote /tmp/fridge-test/entry.txt (103 chars)
3am. third time you've opened me, stared, taken nothing. the cheese thinks you're seeing another fridge
PASS
```

Improvement 2: "the cheese thinks" states the suspicion flatly.
"Is starting to think" makes it gradual — the cheese has been
watching all three visits and is only now drawing conclusions, which
is the drier read.

## Run 3 — final

```
wrote /tmp/fridge-test/entry.txt (117 chars)
3am. third time you've opened me, stared, taken nothing. the cheese is starting to think you're seeing another fridge
PASS single line <=160
```

Final entry: 117 characters, single line, written to
`entry.txt` in the directory given as `argv[1]`, or `/output` when no
argument is passed. `main.py` refuses to write an empty, multi-line,
or over-160-character entry.
