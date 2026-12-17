# Using xenov-block-summary

This usage guide shows how to run xenov-block-summary on YAML documents, from a one-off block summary check to a step in a CI job.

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
