# taguf

Small TypeScript command for bool trace across YAML documents, written so the output can be committed and diffed.

taguf - bool trace for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/j/releases) and [wiki](https://github.com/gomyx/j/wiki)

## Motivation

The short version: a document can hold several streams separated by ---. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx taguf sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:gomyx/j
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
taguf [note] document #1: a document can hold several streams separated by ---
taguf [note] document #2: anchors and aliases can expand exponentially (the billion la
taguf [pass] document #3: tabs are not allowed for indentation, only spaces
taguf [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
taguf [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
taguf [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
taguf [note] document #7: a document can hold several streams separated by ---
taguf [repair] document #8: anchors and aliases can expand exponentially (the billion la
taguf [pass] document #9: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

taguf only handles bool trace for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
