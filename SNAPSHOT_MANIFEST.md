# Snapshot Manifest

Captured on: `2026-12-16`

## Repository Snapshots

| Component | Path | Branch / Tag | Commit SHA | Notes |
| --- | --- | --- | --- | --- |
| Chromium `src` (ToT, `--depth=1`) | `chromium_src/` | `main` | `949799f3698774ed2c7af49f915d185ddbf2110d` | Tip-of-tree snapshot of `chromium/src` |
| V8 (Chromium `DEPS` pinned rev) | `v8/` | `chromium-tot-v8` | `ccbb4fa3f8ef5e06229fa8a562866b07585a6d3a` | Exact `v8_revision` pinned in `chromium_src/DEPS` |
| V8 (ToT with feature intact) | `v8/` | `wasm-inst-trace` (and `main`) | `1c42b35364308cbe3cd25f283cfe2f2a2252bc72` | V8 ToT prior to CL `8994511` |

## Archived Documentation & Patches

- [docs/FEATURE_DOCUMENTATION.md](./docs/FEATURE_DOCUMENTATION.md) — Architecture, flags, binary format, and affected files
- [docs/CodeMetadata.md](./docs/CodeMetadata.md) — WebAssembly `tool-conventions` `metadata.code.trace_inst` specification
- [docs/instrument_tracing_Overview.md](./docs/instrument_tracing_Overview.md) — WebAssembly `instrument-tracing` proposal overview
- [docs/cl_8994511_detail.json](./docs/cl_8994511_detail.json) — Gerrit metadata for removal CL `8994511`
- [docs/cl_3386604_detail.json](./docs/cl_3386604_detail.json) — Gerrit metadata for original implementation CL `3386604`
- [patches/8994511_remove_instruction_tracing.patch](./patches/8994511_remove_instruction_tracing.patch) — Removal CL diff (29 files)
- [patches/3386604_add_wasm_trace_prototype.patch](./patches/3386604_add_wasm_trace_prototype.patch) — Original implementation CL diff
- [patches/restore_instruction_tracing.patch](./patches/restore_instruction_tracing.patch) — Reverse patch to re-apply the feature to future V8/Chromium revisions
- [MAINTAINING.md](./MAINTAINING.md) — Instructions for rebasing, applying patches, and integrating with `gclient`
