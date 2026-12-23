# Contributing

Thanks for looking. This is a small, opinionated library. [`SPEC.md`](./SPEC.md) is the v1 contract. [`DESIGN.md`](./DESIGN.md) is the north star. When they disagree, SPEC wins.

Only [@atifgul99](https://github.com/atifgul99) can push or merge to `main`. Everyone else works on a fork or a feature branch and opens a pull request.

## Dev setup

Use the pinned Node 26.15.1 for development (the build toolchain requires `^24.11.0 || >=26`). Published packages support Node `>=22.12.0`, and CI runs on Node 26 and runs the tests on 22.12.0 and 24 as well. Package manager is **pnpm 12.30.1** (see `packageManager` in the root `package.json`). pnpm settings — overrides, peer-dependency behavior, and build approvals — live in `pnpm-workspace.yaml`. Its `ignoreWorkspaceCycles` setting declares the intentional dev-only cycles between provider tests and shared fakes; published entry points do not import the testing package.

```bash
pnpm install
pnpm lint           # ESLint flat config
pnpm typecheck      # tsc --noEmit across the workspace, examples included
pnpm test:runtime   # the built entries load with every Node built-in blocked
pnpm check:docs     # typecheck the ts code fences in READMEs and docs against the built packages
pnpm test           # vitest, no network
pnpm -r build       # tsup: ESM + CJS + d.ts
pnpm format:check   # Prettier
pnpm quality        # build + format:check + lint + typecheck + check:docs + check:packages + test:runtime + test:scripts + test:audit-gate + test (same gate CI runs)
pnpm example        # network-free end-to-end demo
```

## Dependency holds

Dependencies track the latest stable release. New releases wait out a cooldown (major 7 days, minor 3, patch 1) before adoption. Current holds, rechecked at every refresh:

| Package             | Held at | Reason                                | Released when                            |
| ------------------- | ------- | ------------------------------------- | ---------------------------------------- |
| `typescript`        | 6.0.3   | `typescript-eslint` supports `<6.1.0` | the lint toolchain supports TypeScript 7 |
| `openai`            | 7.80.0  | 7.81 and 7.82 are inside the cooldown | 2026-12-26                               |
| `typescript-eslint` | 8.76.0  | 8.77.0 is inside the cooldown         | 2026-12-24                               |

## Principles

- **Tests never hit a real provider.** Use the fakes in `@gullabs/testing`.
- **Adapters stay thin.** Map request ⇄ raw SDK only. The engine validates config, computes cost, persists.
- **Cost is frozen at write time** (integer micro-USD + `pricingVersion`). GROSS tokens: `cached ⊆ input`, `thinking ⊆ output`.
- **Reject, do not map.** No silent remaps, shims, or compatibility fallbacks: a model id is exact, or an alias its descriptor declares (ADR-033). See `AGENTS.md`.
- **No ambient auth.** Do not read `process.env` for credentials inside the library. The one `process.env` read is the CLI runners' allowlist filter (ADR-046).
- **Scripts.** See [`scripts/README.md`](./scripts/README.md): the offline checks, and the manual live tools (`recapture-fixtures.mjs` refreshes the xAI fixtures and shows the drift; none runs in CI).
- **Postgres integration suites need a throwaway local server.** `packages/drizzle` runs its node-postgres and postgres-js suites only when `ANY_LLM_TEST_POSTGRES_URL` is set; they create and drop a database and write rows. The URL must name a Postgres on this machine (host `127.0.0.1`, any `127.0.0.0/8` address, `::1`, `localhost` or a unix socket path), and the check follows libpq, so a `host` or `hostaddr` query parameter, a `service` parameter, `PGHOST` or `PGHOSTADDR` that points elsewhere is refused too, before any driver connects (`packages/drizzle/src/test-postgres-target.ts`). There is no override. CI has no Postgres service and runs the same behaviour on PGlite.
- **Docs compile.** Every `ts` code fence in a Markdown file is typechecked by `pnpm check:docs`, which finds the files itself (the root `*.md`, `docs/` without `docs/archive/`, and everything under `packages/<name>/`, including the shipped `SKILL.md`); a fence that is deliberately a fragment says ` ```ts no-check `. Changelogs, `DECISIONS.md` and `docs/archive/` are history and are not checked. Put a superseded plan in `docs/archive/`, not under `docs/`.
- Keep the public surface small. Breaking changes follow SemVer. Pre-1.0 minors may break; say so in the changeset.

## Pull requests

1. Branch from `main`.
2. Keep the diff focused. One concern per PR.
3. Add or update tests with the change.
4. Run `pnpm quality` locally.
5. Add a [changeset](https://github.com/changesets/changesets) for any user-facing or published-package change:

   ```bash
   pnpm changeset
   ```

   Docs-only, CI-only, and internal-chore PRs do not need a changeset.

6. Fill in the PR template. Do not paste secrets, live API keys, or provider payloads that contain customer data.

CI must be green. A maintainer reviews and squash-merges.

## What to read first

| File                                             | Why                     |
| ------------------------------------------------ | ----------------------- |
| [`SPEC.md`](./SPEC.md)                           | Build contract          |
| [`docs/architecture.md`](./docs/architecture.md) | How the engine is wired |
| [`DECISIONS.md`](./DECISIONS.md)                 | ADRs                    |
| [`RELEASING.md`](./RELEASING.md)                 | How versions reach npm  |

## Security reports

Do not open a public issue. See [`SECURITY.md`](./SECURITY.md).

## Conduct

Participation is governed by [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).
