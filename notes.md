# vanes

vanes: point it at your DNS records, get a list of aaaa guard findings, nothing more.

vanes - aaaa guard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/j/releases) and [wiki](https://github.com/gomyx/j/wiki)

## Running it

```sh
npx vanes sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:gomyx/j
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name.

## Sample output

```
vanes [note] record #1: TTLs are cached by resolvers, so lowering one takes effect o
vanes [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
vanes [pass] record #3: wildcard records do not match names that exist with other ty
vanes [pass] record #4: TXT records longer than 255 bytes are split into several str
vanes [note] record #5: trailing dots make a name absolute; without one it may be co
vanes [pass] record #6: a CNAME cannot coexist with other records at the same name
vanes [note] record #7: TTLs are cached by resolvers, so lowering one takes effect o
vanes [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
vanes [pass] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
