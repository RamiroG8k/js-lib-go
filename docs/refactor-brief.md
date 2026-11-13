# Refactor brief — js-pkg-go

## If rebuilt today

- **Build**: `bun build` is still the right call, but generate types with
  `dts-bundle-generator` or `tsc --emitDeclarationOnly` in one step instead of a hand-rolled pass.
  Verify the `.d.ts` actually resolves from `dist/index.d.ts`.
- **Publish**: drop the custom `publish.ts` bump logic and use **changesets** (or
  `bumpp` + `npm publish --provenance`). Hand-rolled semver bumps are the bug factory here.
- **CI**: the missing piece. A GitHub Actions matrix (bun × node) running `build`, `test`, and
  `publint`/`attw` on the packed tarball would have caught every mistake this template risked.
- **Package metadata**: `exports` map with `types` first, `files: ["dist"]`, `sideEffects: false`,
  `publishConfig.access: "public"` only when the scope is public.
- **Tests**: `bun test` is fine; add coverage thresholds so `test:coverage` means something.

## Keep

- The **three build intents** — local / dev / prod — as separate scripts.
- **`publish:info`** (dry-run pack) before publishing.
- Per-module folders with co-located `types.ts`.

## Drop

- The `sum()` example — it makes the template look like a library and confuses every reader.
- The hand-rolled argument parser in `scripts/*/index.ts` — `Bun.argv` + a 20-line parser or
  `citty` is enough.

## Recover the code

```bash
git clone https://github.com/RamiroG8k/js-pkg-go && cd js-pkg-go
git checkout legacy-2026-11
```
