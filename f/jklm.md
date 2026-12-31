# vokoc

vokoc checks TLS certificates for dhe findings problems and prints a short, stable report you can diff in CI.

vokoc - dhe findings for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Running it

```sh
python -m vokoc sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: public certificate lifetimes are capped and keep getting shorter. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
vokoc [repair] certificate #1: public certificate lifetimes are capped and keep getting sho
vokoc [pass] certificate #2: intermediate certificates must be sent by the server; client
vokoc [repair] certificate #3: wildcards cover exactly one label, not sub-subdomains
vokoc [pass] certificate #4: the subject CN is ignored by modern clients when a SAN exten
vokoc [repair] certificate #5: PEM bundles can hold certificates in any order, but servers 
vokoc [pass] certificate #6: clock skew on a client makes a fresh certificate look not-ye
vokoc [repair] certificate #7: public certificate lifetimes are capped and keep getting sho
vokoc [note] certificate #8: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
