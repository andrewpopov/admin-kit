# admin-kit project guidelines

`@andrewpopov/admin-kit`: router-neutral, capability-driven React admin UI primitives, shared by the fleet. Apps own routes, transport, policy, authorization enforcement and custom sections. Personal standards load from `~/proj/CLAUDE.md`; this file keeps only the repo's own commands and rules.

## Commands and gates

Run every command through `lane run --repo admin-kit --lane <lane> -- <cmd>` (see `~/proj/CLAUDE.md`, *Tests and lanes*). Only the `firefox` lane is declared in `.lane-broker.json`; other lanes are undeclared and allowed.

| Command | What it checks |
|---|---|
| `npm run lint` | `eslint .` |
| `npm run typecheck` | `tsc --noEmit -p tsconfig.typecheck.json` |
| `npm test` | `vitest run` (unit and jsdom tests under `src/**/__tests__`) |
| `npm run test:pre-push-hook` | `sh .githooks/test-pre-push.sh` |
| `npm run compile` | `tsc` then `scripts/copy-assets.mjs` (writes `dist/`) |
| `npm run verify:dist-fresh` | fails on uncommitted changes under `dist/` or `src/`, rebuilds, and fails if `dist/` differs from the committed one |
| `npm run verify:pack` | packs the tarball, installs it into a throwaway React consumer, checks four root and four `bridges` exports resolve, and runs `admin-kit-conformance` |
| `npm run verify:bins` | `release-kit verify-bins` |
| `npm run test:browser` | compile, render fixtures, Playwright (chromium, webkit) |
| `lane run --repo admin-kit --lane firefox -- npm run test:browser:firefox` | the cross-engine specs on a Linux runner (Firefox cannot launch on the maintainer's Mac) |
| `npm run verify` | the whole chain above plus `npm audit` (moderate for prod deps, high for all) |

- The push gate is `.githooks/pre-push` (enable once with `npm run hooks`): release hygiene, `npm install`, `deploy-kit verify-pins`, then `npm run verify`. Do not use `--no-verify` to get past a red check.
- `dist/` is committed: after a `src/` change run `npm run compile` and commit `dist/`, or `verify:dist-fresh` fails.
- A change under `src/` or to `package.json` needs a fragment: `npm run release:note -- --kind <breaking|added|changed|fixed|security> --slug <slug> --summary "..."`. Release steps: `RELEASING.md`.
- A styling change runs `src/__tests__/styles.test.ts` and `stylesLayerAndType.test.ts`; a layout change also runs the one matching `tests/browser/*.spec.ts` (chromium).

## Architecture rules

The numbered rules, each with its guard or `No guard`, are in [`docs/architecture/rules.md`](../docs/architecture/rules.md). The ones most often broken:

- The package owns mechanism; the host owns policy, routing, transport and authorization. Hiding an action here is never security.
- Zero runtime dependencies. `react` and `react-dom` are peers, `typescript` an optional peer.
- Every `.admin-kit__*` class is private. The public surface is tokens, `data-admin-kit-part` hooks and props ([`styling-surface.md`](../docs/reference/styling-surface.md)).
- Every user-visible string comes from the message catalog, never a literal in a component.
- Every export of an entry point is a compatibility commitment; each is listed in the README `## API`.

## Conventions

- Source is TypeScript under `src/`; the entries are `src/index.ts`, `core`, `react`, `testing` and `bridges`, each an `index.ts`. A component that uses a client-only React API starts with `"use client"`.
- Adapters are defined with a `define*` factory that validates and freezes; a validator throws a plain `Error` with a fixed message.
- UI patterns (tokens, anatomy, states) are in [`docs/design/design-system.md`](../docs/design/design-system.md); reuse one before adding a component.
- Tests sit next to the code in `__tests__`; browser specs and fixtures are in `tests/browser/`.

## Pointers

- Map of the docs: [`docs/README.md`](../docs/README.md). Public API: root `README.md`, `## API`, then `docs/reference/<entry>.md`.
- Fleet boundaries and the catalog entry: `packages-meta`. Code standards: `agent_brain/knowledge/shared-package-standards.md`.
- `CONTRIBUTING.md`, `RELEASING.md`, `SECURITY.md`, `.changes/README.md`.
