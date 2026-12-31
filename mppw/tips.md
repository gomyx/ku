# mejex

I wrote mejex after the third time poodle catalog in TLS certificates broke a release; it is one Python file.

mejex - poodle catalog for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m mejex sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
mejex [pass] certificate #1: wildcards cover exactly one label, not sub-subdomains
mejex [repair] certificate #2: public certificate lifetimes are capped and keep getting sho
mejex [note] certificate #3: the subject CN is ignored by modern clients when a SAN exten
mejex [repair] certificate #4: PEM bundles can hold certificates in any order, but servers 
mejex [note] certificate #5: intermediate certificates must be sent by the server; client
mejex [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
mejex [pass] certificate #7: wildcards cover exactly one label, not sub-subdomains
mejex [pass] certificate #8: public certificate lifetimes are capped and keep getting sho
mejex [repair] certificate #9: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
