# tasuv

tasuv is a Python utility that inspects email addresses and headers for replyto measure issues and returns a precise exit code.

tasuv - replyto measure for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tasuv sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, header lines must be folded under 998 characters.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted.

## Sample output

```
tasuv [note] address #1: the local part is case-sensitive by spec but almost never in
tasuv [pass] address #2: header lines must be folded under 998 characters
tasuv [note] address #3: a valid syntax says nothing about whether the mailbox exists
tasuv [note] address #4: internationalized addresses need SMTPUTF8 support end to end
tasuv [note] address #5: plus addressing (user+tag) is supported by many providers bu
tasuv [pass] address #6: display names with commas must be quoted
tasuv [note] address #7: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tasuv only handles replyto measure for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
