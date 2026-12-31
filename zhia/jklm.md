# kufad

kufad exists because syslog sample on Dockerfiles kept going wrong in our scripts.

kufad - syslog sample for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: the latest tag is mutable and breaks reproducible builds, while ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m kufad sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
kufad [note] instruction #1: the latest tag is mutable and breaks reproducible builds
kufad [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
kufad [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
kufad [repair] instruction #4: build arguments declared before FROM are only visible to FRO
kufad [pass] instruction #5: a .dockerignore file controls what reaches the build context
kufad [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
kufad [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kufad only handles syslog sample for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
