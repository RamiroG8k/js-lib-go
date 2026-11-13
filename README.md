# js-pkg-go

> **Legacy — documentation only.** The source was removed from `main` on 2026-11-13 and is
> preserved at tag [`legacy-2026-11`](https://github.com/RamiroG8k/js-pkg-go/tree/legacy-2026-11).
> This was the template every library in the fleet was scaffolded from (`pos8k-map`, `g8k-ui`,
> `businumbers`). Docs-only means it is no longer cloneable as a starter — see the rebuild notes.

## What it was

A **TypeScript library publishing template**: not a utility library, despite the README. The only
"library" code is an example `sum()` module. Everything else is the pipeline around it:

```
scripts/build/     Bun.build bundling + .d.ts generation
scripts/test/      test runner wrapper (all / file / coverage modes)
publish.ts         version bump + npm publish (patch / minor / major)
src/               example module (sum) + barrel
tsconfig.build.json
```

Bun-native: no tsup, no rollup, no jest — `bun build`, `bun test`, `bun publish`.

## What the scripts did

| Command | Behaviour |
|---|---|
| `build:local` | bundle + types + sourcemaps + a `.tgz` for local install |
| `build:dev` | bundle + types + sourcemaps |
| `build:prod` | bundle + types, minified |
| `test:coverage` / `test:file` | run all tests or a single file, with coverage |
| `publish:patch` / `:minor` / `:major` | bump, build, publish to npm |
| `publish:info` | show the package that would be published |

Each script had its own `help.ts`, `types.ts`, `utils.ts` — the pattern was consistent and worth
copying even if the implementation was not.

## What worked, worth reusing

- **One build command per intent** (`local` / `dev` / `prod`) instead of flag soup.
- `publish:info` before `publish:*` — see the tarball contents before shipping it.
- A `src/<feature>/` folder per module with `types.ts` beside the implementation.
- Bun as the whole toolchain: install, build, test, publish.

## Why it stopped

It served its purpose: `pos8k-map` and `g8k-ui` used this shape. Once the packages existed, the
template stopped being maintained and its README kept the example-library text.

## Rebuild notes

See [docs/refactor-brief.md](docs/refactor-brief.md).

## Recover the code

```bash
git clone https://github.com/RamiroG8k/js-pkg-go && cd js-pkg-go
git checkout legacy-2026-11
bun install && bun run build:prod
```
