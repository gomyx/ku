# quqag

quqag checks TLS certificates for resume catalog problems and prints a short, stable report you can diff in CI.

quqag - resume catalog for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

Background. PEM bundles can hold certificates in any order, but servers expect leaf first. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m quqag sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
quqag [repair] certificate #1: PEM bundles can hold certificates in any order, but servers 
quqag [note] certificate #2: intermediate certificates must be sent by the server; client
quqag [pass] certificate #3: wildcards cover exactly one label, not sub-subdomains
quqag [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
quqag [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
quqag [note] certificate #6: clock skew on a client makes a fresh certificate look not-ye
quqag [repair] certificate #7: PEM bundles can hold certificates in any order, but servers 
quqag [note] certificate #8: intermediate certificates must be sent by the server; client
quqag [note] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
