# piger

piger exists because registry sweep on Dockerfiles kept going wrong in our scripts.

piger - registry sweep for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Running it

```sh
python -m piger sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: each RUN line creates a layer, so cleanup in a later line does not shrink the image. Also, a .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
piger [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
piger [note] instruction #2: a .dockerignore file controls what reaches the build context
piger [pass] instruction #3: build arguments declared before FROM are only visible to FRO
piger [pass] instruction #4: the latest tag is mutable and breaks reproducible builds
piger [repair] instruction #5: ADD auto-extracts local tar archives while COPY does not
piger [note] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
piger [repair] instruction #7: each RUN line creates a layer, so cleanup in a later line do
piger [note] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
