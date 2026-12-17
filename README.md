# xenov-block-summary

I wrote xenov-block-summary after the third time block summary in YAML documents broke a release; it is one TypeScript file.

xenov-block-summary - block summary for YAML documents, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about block summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/xenov-block-summary/releases) and [wiki](https://github.com/gomyx/xenov-block-summary/wiki)

## Motivation

Background. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. On top of that, tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/xenov-block-summary
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xenov-block-summary sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---.

## Sample output

```
xenov-block-summary [note] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xenov-block-summary [repair] document #2: tabs are not allowed for indentation, only spaces
xenov-block-summary [repair] document #3: the Norway problem: unquoted NO, off and y become booleans u
xenov-block-summary [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xenov-block-summary [repair] document #5: anchors and aliases can expand exponentially (the billion la
xenov-block-summary [pass] document #6: a document can hold several streams separated by ---
xenov-block-summary [pass] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xenov-block-summary [repair] document #8: tabs are not allowed for indentation, only spaces
xenov-block-summary [repair] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
