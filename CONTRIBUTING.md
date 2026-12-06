# Contributing to nodelib

`nodelib` holds the glue the A-Novel frontends and JS/TS tooling share, so no repository copies it from another. It is the JS/TS counterpart of [`golib`](https://github.com/a-novel-kit/golib). The pnpm workspace publishes small, focused packages under the `@a-novel-kit/` scope.

Set up your machine with the [developer guide](https://a-novel-kit.github.io/stack/), and read the [README](./README.md) first for the package catalog. [Libraries](https://a-novel-kit.github.io/stack/architecture/#libraries) defines what a library is, and when a package graduates to its own repository. The practice every browser codebase follows lives in [Frontend](https://a-novel-kit.github.io/stack/practices/frontend), [Svelte](https://a-novel-kit.github.io/stack/practices/svelte) and [Frontend tests](https://a-novel-kit.github.io/stack/practices/frontend-tests).

## Repo layout

`nodelib` is a [pnpm](https://pnpm.io) workspace. One repository hosts several packages that share tooling and a single version. Each package lives under `packages/*`, with its own `package.json` and build config; the [README](./README.md#packages) lists them.

The `pnpm-workspace.yaml` **catalog** pins each shared dependency once, so every package resolves the same version. `packages/configs/vite-library.ts` holds the build every package shares, published as `ViteLibrary`, and `tsconfig.base.json` and `tsconfig.build.json` the TypeScript and declaration options every package extends. A new package also needs its `build:<name>` and `lint:typecheck:<name>` scripts in the root `package.json`, and a project in `vitest.config.ts`.

## Working in the repo

Run every command from the repo root. Install the workspace, then build it once:

```bash
pnpm install
pnpm build
```

The workspace formats and lints itself with its own config package, read from `dist/`. Rebuild it with `pnpm build:config` after a change to `packages/configs`.

```bash
pnpm format    # rebuild the config package, then apply Prettier
pnpm lint      # Prettier check, type check and ESLint
pnpm test      # Vitest, with each *.test.ts beside its source
```

CI runs `pnpm lint:ci` and `pnpm test:ci`, which build the packages they read first. Run `pnpm format` before committing, since CI fails on any Prettier difference.

## Publishing

The packages share one version and release together to GitHub Packages: the release tag publishes every package. [Releases](https://a-novel-kit.github.io/stack/process/releases) explains how a release is cut and who approves it.

## The bar for additions

`nodelib` stays small. Weigh any addition against three questions:

- Does a well-maintained library already do it? Use that library, without a wrapper here.
- Does only one project need it? Keep it there until a second one does.
- Has a package grown a broad API of its own? It then [graduates](https://a-novel-kit.github.io/stack/architecture/#libraries) into its own repository, with the obligations of a standalone public package.

A good fit is a small, dependency-light helper that several projects share and nothing upstream covers cleanly.

## Questions?

[Open an issue](https://github.com/a-novel-kit/nodelib/issues) with logs and environment details.
