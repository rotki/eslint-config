# Contributing to @rotki/eslint-config

How to set up the repository, check a change, try it in a consumer, and write commits and pull requests.
The rules for the code itself, the checks each kind of change needs, upstream syncs, dependency updates and
releases are in [AGENTS.md](./AGENTS.md), which applies to people as much as to agents.

This package is one of several rotki frontend repositories. The
[rotki docs](https://docs.rotki.com/contribution-guides/vue-typescript#repositories) describe how they fit
together, the Vue and TypeScript conventions they share, and the dependency policy.

## Setup

Requirements:

- The Node version in `.nvmrc` (24); `engines` rejects other majors.
- pnpm 12. Run `corepack enable` once and the version pinned in `packageManager` is picked up
  automatically.
- Docker and [uv](https://docs.astral.sh/uv/) only if you change `.github/workflows/`, for
  `pnpm run lint:workflows`.

```sh
pnpm install --frozen-lockfile
pnpm run build
```

Build before anything else, and again after every source change. `pnpm run lint` loads this repository's
own config from the built `dist/` and fails without it. The tests lint their fixtures with `dist/` too:
with a stale build they test old code, and with no build they delete the expected outputs and still pass.

Use pnpm for everything (`pnpm dlx` instead of `npx`). pnpm refuses packages published less than 7 days
ago (`minimumReleaseAge`); if an install fails on a fresh release, wait or pick an older version.
`@rotki/eslint-plugin` is exempt.

## Checking a change

```sh
pnpm run build
pnpm run typecheck
pnpm exec vitest run
pnpm run lint
```

CI runs the same steps, plus commitlint and, when workflows change, actionlint and zizmor.

- `pnpm exec vitest run -u` updates the snapshots in `test/__snapshots__/` and `fixtures/output/`. Read
  every changed snapshot before you commit it: each change must be explained by your commit.
- `pnpm run dev` rebuilds on save and opens `@eslint/config-inspector`, which shows the resolved config
  and the rules each file gets.
- A change that can alter lint results (a rule, an option default, a plugin update) also needs checking
  against the rotki frontend. AGENTS.md, "Checking a change against the rotki frontend", has the steps.
  For a quick look in any consumer, see
  [trying an unreleased package build](https://docs.rotki.com/contribution-guides/vue-typescript#trying-an-unreleased-package-build-in-a-consumer).

The layout of `src/`, and how to change a rule or add a config, are in AGENTS.md.

## Commits and pull requests

- Conventional commits with the types `@commitlint/config-conventional` accepts: `type(scope): subject`,
  imperative, lower case, no trailing period. commitlint checks this in the `commit-msg` hook and in CI.
- The GitHub release notes are generated from the `feat` and `fix` subjects, so make each subject say what
  changes for someone linting with this config. A change that makes consumers' lint report new errors is
  usually a `feat!` with a `BREAKING CHANGE:` footer; AGENTS.md, "Versioning", says where the line is.
- Explain in the body why a rule is configured differently from upstream, and how many reports a rule
  change produced on the rotki frontend.
- Each commit stands alone: it builds, typechecks and passes the tests, with its own snapshot changes.
- The pre-commit hook runs `eslint --fix` on the staged files. Do not skip it with `--no-verify`.
- A commit made by an AI agent ends with the `LLM-Model:` and `Harness:` trailers described in AGENTS.md.
- A pull request targets `main` and is based on the latest `main`. Say what changed, why, and which checks
  you ran.

## Contact

Questions go to the [rotki Discord](https://discord.rotki.com) or an issue on this repository.
