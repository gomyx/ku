# jemug

jemug exists because onbuild recap on Dockerfiles kept going wrong in our scripts.

jemug - onbuild recap for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m jemug sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
jemug [note] instruction #1: the latest tag is mutable and breaks reproducible builds
jemug [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
jemug [pass] instruction #3: a .dockerignore file controls what reaches the build context
jemug [pass] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
jemug [note] instruction #5: build arguments declared before FROM are only visible to FRO
jemug [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
jemug [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
jemug [pass] instruction #8: each RUN line creates a layer, so cleanup in a later line do
jemug [pass] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
