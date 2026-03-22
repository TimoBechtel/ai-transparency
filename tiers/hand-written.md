# Hand Written

Humans wrote the shipped code. AI may have helped, but it did not materially author accepted code.

## Use when

- Humans wrote the code that ships.
- AI have have been used for research, debugging, discussion, or code suggestions.
- Maintainers can honestly say the accepted code is human-authored.

## Do not use when

- AI-generated code was copied into the repository and kept as shipped code.
- AI wrote meaningful functions, files, or code blocks that stayed in the final result.

## Examples

- A developer writes a feature by hand and uses AI to explain an error message.
- A maintainer asks for refactoring ideas, then rewrites the solution themselves.
- AI suggests a one-line fix, but the merged code is rewritten before it ships.

## Edge cases

- Tiny completions do not automatically move a repo out of `Hand Written` if they do not amount to material authorship.
- Docs, issue triage, release notes, and commit messages do not affect the code tier.
- If you cannot honestly say the shipped code is still human-written, move up to [`Coauthored`](./coauthored.md).

## Why not the adjacent tier?

[`Coauthored`](./coauthored.md) starts once AI-generated code becomes part of what ships. `Hand Written` still means the code itself is human-written.
