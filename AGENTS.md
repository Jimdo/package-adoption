# package-adoption

This file is the source of truth for AI assistant guidance in this repository. `CLAUDE.md` is a symlink to this file so that Claude Code, Codex, Copilot, and other agents share the same rules.

CLI and library that finds where an npm package is used across a GitHub org, with version and path per repo. Published to npm as `package-adoption` (public, MIT). Run by hand (`npx package-adoption`) to see which repos in an org use a package. A version bump merged to `main` or `beta` publishes from the Release workflow through npm trusted publishing, so no npm token is stored anywhere.

## Run it

Node 24.15.0 and npm 12.1.0 (`volta` pin in `package.json`; `engines` allows node 24.15 and npm 12.0 or later). Every dependency is public, so no npm token is needed to install.

```sh
npm ci
cp config.example config.json    # fill in org, ghAuthToken (PAT with scope repo), pkgName
npm run dev                      # bin/cli.ts through ts-node, reads ./config.json
npm run dev -- --output out.json
```

Without `config.json` the CLI takes `--org=<org> --token=<pat> --pkg=<package>`. The published CLI (`npx package-adoption`) takes the same flags. `config.json` is git-ignored.

## Test it

```sh
npm test            # vitest run --coverage, test/**/*.spec.ts
npm run typecheck   # tsc --noEmit, not run in CI. Red today: two TS2883 errors in src/__mocks__/octokitInit.ts, not from any bump
npm run check       # biome check --write ./src/, not run in CI
```

CI on a PR is one job, `build` (pr.yml): node from `volta.node`, npm pinned to `volta.npm`, `npm ci`, `npm run build`, `npm test`. Merging to `main` needs the `build` check green and one approving review (branch protection and a repo ruleset both say so). An org ruleset and the repo ruleset require signed commits. The pre-commit hook runs lint-staged (biome on staged `.ts`) and `vitest run`.

## Where to be careful

- Nothing derives the version from commits. `npm run semantic-release` is `repo-scripts/npm-release.ts`: it publishes the version in package.json and exits 0 if that version is already on npm. A merge without a version bump publishes nothing. A version bump on `main` publishes `latest` right away; on `beta` it publishes under the `beta` tag when the version string contains `beta`.
- `npm version` runs `postversion`, which pushes the `v<version>` tag to origin at once.
- The release script, `postversion` and `npm run dev` go through `node --loader ts-node/esm`. TypeScript majors are ignored in dependabot.yml because TS 7 breaks ts-node 10.
- GitHub code search returns stale or duplicate files, so the version in the output can be wrong (see README). Secondary rate limits are logged, not retried.
- Dependabot PRs are assigned through `assignees` in `.github/dependabot.yml`. The Actions job that other repos use for this was removed here on purpose (see the commit that deleted `dependabot-assignee.yml`). Do not bring it back.
- Do not commit, push or open PRs unless asked.

## Before you merge a bump

- Any bump: the `build` check covers install, compile and the three specs. Read the changelog for runtime deps.
- `@octokit/*`, `yargs`, `type-fest`, `validate-npm-package-name`: tests mock octokit, so run `npm run dev` against one package and compare the output with the previous version.
- `typescript`, `ts-node`: `npm run typecheck` (compare against the two known errors), then `npm run dev` (the ts-node loader). Pull in a human for a major.
- `vitest`, `@vitest/coverage-v8`, `@biomejs/biome`: `npm test` and `npm run check`. Biome bumps can rewrite files.
- GitHub Actions: check that the version comment next to the new SHA matches the tag.
- `volta.node` or `volta.npm`: CI reads both from `package.json`, so this changes CI too.

Could not run a check? Say so under "Needs a human" in the PR instead of claiming it.
