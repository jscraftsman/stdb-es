# SpacetimeDB 2.18 support

**Status: on-going**

> Active spec-change record. It may be updated while the work is in progress. When all phases are
> complete, change the status to `completed` and treat it as readonly historical data.

## Scope

SpacetimeDB 2.18.0 adds Rust SDK automatic reconnection (with a Rust SDK callback signature breaking
change), fixes zero-argument view database recovery on missing `st_view_param`, fixes TypeScript
`spacetime init` template script generation, improves SQL-returning view refresh targeting, and
includes internal snapshot/tiered-storage memory-management work.

This record tracks raising `stdb-es`'s supported floor to 2.18.x and verifying the existing
framework-neutral API against 2.18.0 without changing core package behavior.

- Core API remains framework-neutral; `.` and `./client` gain no framework, DOM, or Node-only APIs.
- No core API signature change is planned for 2.18 compatibility.
- The peer floor becomes `spacetimedb >=2.18.0 <3`; the dev dependency and CI CLI are pinned to
  `2.18.0`.
- `stdb-es/testing/integration` remains Node/CLI-only.
- This record does not touch `CHANGELOG.md`; release notes stay maintainer-owned.

## Decisions

- Raise the peer floor even without code changes, so the supported/tested contract matches the
  toolchain used for verification.
- Keep the peer range below `3`; 2.18.0 is the tested floor, not a claim about future major versions.
- Do not add a `ctx.from`/SQL-returning view wrapper in this change; current server views use
  `db.<table>.by...filter(...)` and no migration abstraction is needed.
- Regenerate committed example bindings with CLI 2.18.0 because generated bindings are version-specific.

## Phases

- [x] Phase 1 — Version floor and toolchain alignment: raise peer/dev/CI versions, update active docs,
      and add this record.
- [x] Phase 2 — Regenerate bindings and revalidate examples: regenerate committed bindings with CLI
      2.18.0 and rerun example typechecks/tests/builds/integration checks.
- [ ] Phase 3 — Live smoke and closeout: run live smoke on a disposable 2.18.0 server, confirm normal
      republish, and close this record as `completed`.

## Phase 1 verification

- `package.json` now declares `spacetimedb >=2.18.0 <3` as a peer dependency and `spacetimedb@2.18.0`
  as the dev dependency.
- CI is pinned to SpacetimeDB CLI `2.18.0`.
- Active docs now state the 2.18.0 floor / 2.18.x tested line where they describe current support.
- No package source or public API signatures changed.

## Phase 2 verification

- SpacetimeDB CLI `2.18.0` (commit `09abb90d0d2078e2bccbc995f06134addf89d8b3`) was installed and used.
- Regenerated committed bindings for `react-counter`, `phaser-counter`, and `permissions`; diffs were
  limited to generated CLI version/comment metadata (no hand edits).
- `npm run example:react-counter:typecheck`, `npm run example:phaser-counter:typecheck`, and
  `npm run example:permissions:typecheck` passed.
- `npm run example:react-counter:test`, `npm run example:phaser-counter:test`, and
  `npm run example:permissions:test` passed.
- `npm run example:react-counter:build`, `npm run example:phaser-counter:build`,
  `npm run example:permissions:build`, and `npm --prefix examples/permissions/web run build` passed.
- Live integration suites passed on disposable local servers: React 5/5, Phaser 5/5, Permissions 4
  passed + 1 skipped (opt-in real-Google-token test).

## Current state

Phase 2 is ready for review. Phase 3 (live smoke and closeout) is next. No public API signatures have
changed.
