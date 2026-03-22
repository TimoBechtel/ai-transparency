# AI Transparency Badge

I think we should add transparency about the use of AI in our codebases. This repo gives you a spec with a self-assessed tier system for the use of AI.

Goal is not to judge, but instead provide a way to make it more transparent.

## Tiers

| Tier | Preview | Summary |
| --- | --- | --- |
| [`hand-written`](./tiers/hand-written.md) | [![AI Level: Hand Written](https://img.shields.io/badge/AI%20Level-Hand%20Written-5b7f4b)](https://github.com/timobechtel/ai-transparency/blob/main/tiers/hand-written.md) | Humans wrote the shipped code. AI may have helped, but not as a material author of accepted code. |
| [`coauthored`](./tiers/coauthored.md) | [![AI Level: Coauthored](https://img.shields.io/badge/AI%20Level-Coauthored-5f8b7a)](https://github.com/timobechtel/ai-transparency/blob/main/tiers/coauthored.md) | The shipped code includes AI-generated code, and humans still understand every shipped line. |
| [`generated`](./tiers/generated.md) | [![AI Level: Generated](https://img.shields.io/badge/AI%20Level-Generated-5d7fa3)](https://github.com/timobechtel/ai-transparency/blob/main/tiers/generated.md) | AI wrote the shipped code, and humans reviewed every shipped line before merge or release. |
| [`vibe-coded`](./tiers/vibe-coded.md) | [![AI Level: Vibe Coded](https://img.shields.io/badge/AI%20Level-Vibe%20Coded-6b6fb3)](https://github.com/timobechtel/ai-transparency/blob/main/tiers/vibe-coded.md) | AI wrote the shipped code, and humans did not review the code itself before merge or release. |

## Badges

### Hand Written

```md
[![AI Level: Hand Written](https://img.shields.io/badge/AI%20Level-Hand%20Written-5b7f4b)](https://github.com/timobechtel/ai-transparency/blob/main/tiers/hand-written.md)
```

### Coauthored

```md
[![AI Level: Coauthored](https://img.shields.io/badge/AI%20Level-Coauthored-5f8b7a)](https://github.com/timobechtel/ai-transparency/blob/main/tiers/coauthored.md)
```

### Generated

```md
[![AI Level: Generated](https://img.shields.io/badge/AI%20Level-Generated-5d7fa3)](https://github.com/timobechtel/ai-transparency/blob/main/tiers/generated.md)
```

### Vibe Coded

```md
[![AI Level: Vibe Coded](https://img.shields.io/badge/AI%20Level-Vibe%20Coded-6b6fb3)](https://github.com/timobechtel/ai-transparency/blob/main/tiers/vibe-coded.md)
```
