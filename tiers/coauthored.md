# Coauthored

The shipped code includes AI-generated code, and humans still understand every shipped line.

## Use when

- AI wrote some functions, files, or code blocks that remain in the shipped code.
- Humans edited, integrated, and reviewed the result closely enough to stand behind every line.
- A maintainer could explain how the shipped code works without treating any part of it as a black box.

## Do not use when

- The shipped code is still meaningfully human-written overall, with AI used only as help or suggestions.
- AI wrote essentially all of the shipped code and humans mainly reviewed the final result.

## Examples

- AI drafts a parser, and a human rewrites part of it, wires it into the system, and understands the final code.
- A maintainer accepts an AI-generated test helper and a small controller, then edits both before merge.
- A feature starts from AI output, but humans shape the architecture and own the final implementation line by line.

## Edge cases

- This tier is about mixed authorship, not percentages. A few meaningful AI-authored sections are enough.
- Understanding every line matters more than whether the human edits were large or small.
- If humans did not materially write the shipped code, move up to [`Generated`](./generated.md).

## Why not the adjacent tiers?

[`Hand Written`](./hand-written.md) is for human-written code. [`Generated`](./generated.md) is for code AI wrote end to end, with humans reviewing rather than co-writing it.
