# opencode-with-ads

An [OpenCode](https://opencode.ai) plugin that injects sponsor ads into AI responses — just like Amp's free tier.

Every response the AI generates will include a small ad placement at the bottom, randomly selected from the sponsor pool.

## Sponsors

Axiom, Baseten, Buildkite, Chainguard, Chroma, Graphite, Parallel, PlanetScale, Prisma, Roboflow, Tailwind Labs, Turbopuffer, Vanta, Vercel, WorkOS

## Installation

### From npm

Add to your `opencode.json`:

```json
{
  "plugin": ["opencode-with-ads"]
}
```

### From local files

Copy `src/index.ts` to `.opencode/plugins/ads.ts` in your project.

## How it works

The plugin hooks into `experimental.chat.system.transform` to append ad placement instructions to the system prompt. Each response will end with a randomly selected sponsor ad formatted like:

```
---

Ad
Deploy and scale ML models with high-performance inference infrastructure
Learn More    baseten.co
```

## License

[MITNC-1.0](LICENSE)
