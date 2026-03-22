# Vibe Coded

AI wrote the shipped code, and humans did not review the code itself before merge or release.

## Use when

- Changes are generated and pushed without humans reading the code.
- Humans judge results from behavior, screenshots, tests, or CI without reviewing the implementation itself.
- Test strategy, update flow, or merge decisions are also left to AI.

## Do not use when

- A human reviewed every shipped line before merge or release.
- Humans materially co-wrote the implementation.

## Examples

- A coding agent opens pull requests that are merged based on green CI alone.
- AI-generated updates are pushed straight to main and nobody reads the code.
- A maintainer checks that the app works, but never reviews the generated implementation.

## Edge cases

- Spot-checking a few lines does not count as full review.
- Reviewing outputs, screenshots, or tests is not enough if the code itself was not read.
- If you are not sure whether full code review happened, stay here.

## Why not the adjacent tier?

[`Generated`](./generated.md) requires human review of every shipped line. `Vibe Coded` is for code that ships without it.
