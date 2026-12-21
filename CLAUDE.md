# neuroevolve

Tiny, seeded neuroevolution for TypeScript and JavaScript: evolve small neural networks with selection, crossover and mutation, plus a live network inspector you can drop into a page. Zero runtime dependencies, published on npm as [`neuroevolve`](https://www.npmjs.com/package/neuroevolve). It powers Evolve Racer (`~/Code/evolve-racer`).

Shared rules for all repos: `~/Code/CLAUDE.md`.

## Stack

TypeScript library compiled with `tsc` to `dist/` (`.js` + `.d.ts`). The package runs on Node 18+; the dev tools (Vitest 5) need Node 22+. CLI in `bin/` (`npx neuroevolve demo`).

## Commands

```sh
npm ci
npm run build          # rm -rf dist && tsc -p tsconfig.build.json
npm run typecheck      # tsc -p tsconfig.build.json --noEmit
npm test               # vitest run (engine, inspector, CLI)
npm pack --dry-run     # check what would be published
node examples/cartpole/train.mjs   # after build: Node cart-pole example
npx serve .            # after build: open /examples/cartpole/ for the browser example
```

CI (`.github/workflows/ci.yml`) on PRs and pushes to `main`: build, typecheck, test, pack, then installs the packed tarball on Node 18 and 22 and runs it.

## Release

Publishing is `npm publish` (runs `prepublishOnly`: build + test). Never publish, bump the version, or push to `main` without Krrish's yes. There is no web deploy and no preview link for this repo; say so in PRs.

## Key folders

- `src/`: `network.ts`, `operators.ts`, `population.ts`, `rng.ts`, `sensors.ts`, `index.ts` (public API), `inspector/` (the `neuroevolve/inspector` entry).
- `bin/`: the CLI (`neuroevolve.js` entry, `demo.js`, cart-pole demo, arg parsing, terminal helpers).
- `test/`: one Vitest file per module plus `cli.test.ts`.
- `examples/cartpole/`: Node and browser examples.
- `docs/`: README banner and demo animation.

## Status

_Updated 2026-12-21._

- `neuroevolve@0.1.0` is published on npm (last modified 2026-12-14). `main` (`d2c81e0`) is clean and pushed.
- The engine was extracted from evolve-racer into this standalone repo; evolve-racer now installs it from npm.
- Next: the README's npm badge is still a static placeholder (see the HTML comment above it); swap it for the live shields.io badge now that the package is published.
