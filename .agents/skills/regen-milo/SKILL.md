---
name: regen-milo
description: >-
  Regenerates TypeScript protobuf bindings (*.pb.ts) in milo/ui, including
  TurboCI protos.
---

# Regenerate Milo UI TypeScript protos

Run `scripts/gen_proto.sh` from `infra/go/src/go.chromium.org/luci/milo/ui`
with the infra Go environment loaded (so `protoc` is on `PATH`).

## Commands

Run from the `infra_superproject` root.

To regenerate all protos **including** TurboCI (`src/proto/turboci`):

```bash
eval "$(./infra/go/env.py)" && \
  cd infra/go/src/go.chromium.org/luci/milo/ui && \
  npm run gen-proto -- --turboci
```

To regenerate only non-TurboCI protos (skips `src/proto/turboci`):

```bash
eval "$(./infra/go/env.py)" && \
  cd infra/go/src/go.chromium.org/luci/milo/ui && \
  npm run gen-proto
```

## Notes

- `gen_proto.sh` defaults `GENERATE_TURBOCI=0`, so plain `npm run gen-proto`
  leaves `src/proto/turboci` untouched. Passing `--turboci` (or setting
  `GENERATE_TURBOCI=1`) clones
  `https://chromium.googlesource.com/infra/turboci/proto` at HEAD into a temp
  dir and compiles `turboci/graph/**/*.proto` and `turboci/data/**/*.proto`.
- `milo/ui/node_modules` must be installed (`npm ci` in `milo/ui`) so
  `node_modules/.bin/protoc-gen-ts_proto` is available.
- Passing `--turboci` still regenerates all other protos (`chromiumos`,
  `fleetconsole`, `unifiedfleet`, `analysis`, `buildbucket`, `milo`,
  `resultdb`). If only TurboCI changes are wanted, check `git status` and
  revert the unrelated paths.

## Verify

Check which generated files changed:

```bash
git -C infra/go/src/go.chromium.org/luci status --short milo/ui/src/proto
```
