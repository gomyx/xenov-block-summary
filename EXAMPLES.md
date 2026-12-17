# xenov-block-summary examples

Worked examples for xenov-block-summary: each one shows a small input with a block summary problem and the exact report it produces.

## Example 1

```
$ xenov-block-summary sample1.txt
xenov-block-summary: document 1: ok (block summary)
```

Exit status: 0.

## Example 2

```
$ xenov-block-summary sample2.txt
xenov-block-summary: document 2: fix (block summary)
```

Exit status: 1.

## Example 3

```
$ xenov-block-summary sample3.txt
xenov-block-summary: document 3: warn (block summary)
```

Exit status: 1.

