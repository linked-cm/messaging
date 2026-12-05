---
summary: Packaging follow-up — sideEffects names the unpublished src/package.ts, so bundlers drop the package registration module.
status: open
date: 2026-12-05
origin: Peace Game review of PR #10 (plan 059 step 1d, report 001)
---

# 001 · Follow-ups

## 1. `sideEffects` drops the package registration

**Problem.** `package.json` `sideEffects` lists `./src/package.ts` and
`./src/MessageClient.module.css`. `src/` is not published (`files` has `lib` only), so the
`./src/package.ts` entry matches nothing in the installed package. A bundler that honours
`sideEffects` treats `lib/esm/package.js` — the `linkedPackage('@_linked/messaging', …)`
registration that `lib/esm/index.js` imports for its side effect — as side-effect free and
drops it when no export from it is used.

**Reproduction (Peace Game reviewer).** Bundling an app that imports `@linked.cm/messaging`
with esbuild: the CSS is kept, but the package registration module is dropped. The same
happens with the published 0.3.1 and with PR #10 (0.4.0), so it is not a core-3 regression.
Adding the emitted path `./lib/esm/package.js` to `sideEffects` kept the registration in the
same test.

**Fix (later release).** Name the emitted files in `sideEffects`:
`./lib/esm/package.js` and the emitted CSS (`./lib/esm/MessageClient.module.css`), replacing
or alongside the `./src/...` entries. Release as a patch with a changeset.

**Verification.** Peace Game verifies that the registration survives in its packaged adoption
build. In this repo, a bundle check (esbuild with `--bundle` on an entry importing the root)
that asserts the `@_linked/messaging` registration is present would guard it.
