# xenov-block-summary design notes

These design notes explain why xenov-block-summary keeps its block summary report sorted, small and free of runtime dependencies.

Covers block summary for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A document can hold several streams separated by ---, so this case is handled explicitly.
