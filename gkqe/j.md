# qorac

qorac exists because asterisk outline on YAML documents kept going wrong in our scripts.

qorac - asterisk outline for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx qorac sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces.

## Sample output

```
qorac [pass] document #1: the Norway problem: unquoted NO, off and y become booleans u
qorac [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
qorac [note] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
qorac [note] document #4: anchors and aliases can expand exponentially (the billion la
qorac [repair] document #5: a document can hold several streams separated by ---
qorac [repair] document #6: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qorac only handles asterisk outline for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest document that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
