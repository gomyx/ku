# sijoq

I wrote sijoq after the third time capadd recap in Dockerfiles broke a release; it is one Python file.

sijoq - capadd recap for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

The short version: a .dockerignore file controls what reaches the build context. Also, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m sijoq sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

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
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
sijoq [note] instruction #1: a .dockerignore file controls what reaches the build context
sijoq [repair] instruction #2: build arguments declared before FROM are only visible to FRO
sijoq [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
sijoq [repair] instruction #4: the latest tag is mutable and breaks reproducible builds
sijoq [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
sijoq [repair] instruction #6: ADD auto-extracts local tar archives while COPY does not
sijoq [pass] instruction #7: a .dockerignore file controls what reaches the build context
sijoq [pass] instruction #8: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sijoq only handles capadd recap for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
