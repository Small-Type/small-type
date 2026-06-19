# Duration

Modern TypeScript monorepo scaffolded with pnpm, Turborepo, Biome, Vitest, Changesets, and npm publishing.

## Layout

- `apps/*` for future applications.
- `packages/typescript-config` for shared TypeScript configuration.
- `packages/example` as a publishable example package.

## Commands

- `pnpm install` installs workspace dependencies.
- `pnpm check` runs package checks through Turborepo.
- `pnpm build` builds all packages.
- `pnpm test` runs Vitest across packages.
- `pnpm changeset` creates a release changeset.
- `pnpm release` builds, checks, and publishes changed packages with Changesets.

## Publishing

The `Release` GitHub Actions workflow runs on pushes to `main`. It opens version PRs when changesets are present and publishes changed packages to npm after those version PRs are merged.

Set the `NPM_TOKEN` repository secret before publishing.
