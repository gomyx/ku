# dibah

dibah exists because servfail assay on DNS records kept going wrong in our scripts.

dibah - servfail assay for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dibah sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
dibah [pass] record #1: TXT records longer than 255 bytes are split into several str
dibah [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
dibah [note] record #3: wildcard records do not match names that exist with other ty
dibah [pass] record #4: trailing dots make a name absolute; without one it may be co
dibah [pass] record #5: a CNAME cannot coexist with other records at the same name
dibah [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

dibah only handles servfail assay for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
