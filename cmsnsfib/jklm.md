# zacan

I wrote zacan after the third time kyber review in TLS certificates broke a release; it is one Python file.

zacan - kyber review for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## Running it

```sh
python -m zacan sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
zacan [pass] certificate #1: wildcards cover exactly one label, not sub-subdomains
zacan [repair] certificate #2: clock skew on a client makes a fresh certificate look not-ye
zacan [note] certificate #3: PEM bundles can hold certificates in any order, but servers 
zacan [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
zacan [repair] certificate #5: intermediate certificates must be sent by the server; client
zacan [repair] certificate #6: the subject CN is ignored by modern clients when a SAN exten
zacan [repair] certificate #7: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zacan only handles kyber review for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
