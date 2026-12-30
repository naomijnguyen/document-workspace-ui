# Test log

> Protects the document workspace: routing, search and what may be published.

**Latest result: Passed** · December 30, 2026 · version `c473e98`

| Suite | What it checks | Result | Passed | Failed | Skipped | Time |
|---|---|---|---|---|---|---|
| Workspace tests | Page addresses, document search and the public file boundary. | Passed | 5 | 0 | 0 | 0.5s |
| Type check | TypeScript finds no mismatched types. | Passed | 1 | 0 | 0 | 3.0s |

## Not covered yet

- The file tree, terminal and reader have no browser tests.

## Every test

<details><summary>Workspace tests (5)</summary>

`npm test`

- Passed: safeDecode decodes valid escapes and leaves malformed ones as-is
- Passed: empty and punctuation-only searches do not match
- Passed: architecture search ranks the architecture sample first
- Passed: source edition excludes private material and model-call code
- Passed: sample navigation targets exist

</details>

<details><summary>Type check (1)</summary>

`npx tsc --noEmit`

This command reports one overall result.

</details>

## History

| Date | Version | Result | Passed | Failed | Skipped |
|---|---|---|---|---|---|
| 2026-12-30 10:30 | `c473e98` | Passed | 6 | 0 | 0 |
