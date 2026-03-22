# Generated

AI wrote the shipped code, and humans reviewed every shipped line before merge or release.

## Use when

- Humans did not materially write the implementation.
- AI made the main coding decisions and produced the shipped code.
- A human read and reviewed every shipped line before it shipped.

## Do not use when

- Humans materially co-wrote the implementation.
- Humans approved behavior, tests, or outputs without actually reviewing the code itself.
- No human can confidently say every shipped line was reviewed.

## Examples

- An agent generates a feature branch, and a maintainer reads every changed line before merging it.
- AI produces a complete utility module, and a human reviews the full file before release.
- A repository is built mostly through prompts, but a human does line-by-line review on each shipped change.

## Edge cases

- Running tests is not the same as reviewing code.
- Reviewing only the diff is enough if the diff covers every shipped line that changed.
- If review is partial, unclear, or missing, move up to [`Vibe Coded`](./vibe-coded.md).

## Why not the adjacent tiers?

[`Coauthored`](./coauthored.md) is still mixed authorship. [`Vibe Coded`](./vibe-coded.md) starts when code ships without human code review.
