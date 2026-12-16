# Maintaining V8 WebAssembly Instruction Tracing Independently

This workspace contains:
- `docs/` — Archived specifications (`CodeMetadata.md`, `instrument_tracing_Overview.md`), Gerrit CL metadata (`cl_8994511_detail.json`, `cl_3386604_detail.json`), and architecture summary ([FEATURE_DOCUMENTATION.md](./docs/FEATURE_DOCUMENTATION.md)).
- `patches/` —
  - `8994511_remove_instruction_tracing.patch`: The upstream removal CL (`https://crrev.com/c/8994511`).
  - `3386604_add_wasm_trace_prototype.patch`: The original implementation CL (`https://crrev.com/c/3386604`).
  - `restore_instruction_tracing.patch`: Clean reverse patch generated against V8 ToT to re-add the feature after CL `8994511` lands.
- `v8/` — Full Git clone of `v8/v8` on branch `wasm-inst-trace` with the feature intact.
- `chromium_src/` — Shallow tip-of-tree snapshot of `chromium/src` (see `SNAPSHOT_MANIFEST.md` for exact commit SHAs and `DEPS` V8 pin).

---

## Option A: Re-applying the Feature to a Future V8 / Chromium Checkout

Once upstream CL `8994511` lands, future Chromium/V8 checkouts will no longer include `--experimental-wasm-instruction-tracing` or `--wasm-trace-native`. To restore it on a newer V8 revision:

```powershell
cd path\to\v8   # or path\to\chromium\src\v8
git checkout -b wasm-inst-trace
git apply --3way path\to\chromium_trace\patches\restore_instruction_tracing.patch
```

If there are merge conflicts due to later V8 refactors:
1. Resolve conflicts in the affected files (most commonly `src/wasm/function-body-decoder-impl.h`, `src/wasm/module-decoder-impl.h`, or `src/flags/feature-flags.h`).
2. Regenerate an updated patch for your fork:
   ```powershell
   git add -A
   git commit -m "[wasm] Restore instruction-tracing prototype"
   git format-patch -1 HEAD --stdout > restore_instruction_tracing.patch
   ```

---

## Option B: Updating This `v8/` Repository & Rebasing

To pull newer upstream V8 commits and keep your `wasm-inst-trace` branch on top (after `8994511` lands):

```powershell
cd v8
git fetch origin
git checkout main
git merge --ff-only origin/main

# Create/update a branch from main and apply the restore patch:
git checkout -B wasm-inst-trace main
git am ..\patches\restore_instruction_tracing.patch
```

---

## Option C: Using Your V8 Fork Inside a Full Chromium `gclient` Build

If you later set up `depot_tools` and a full Chromium build (`fetch chromium` / `gclient sync`):

1. Push your `wasm-inst-trace` branch to your own V8 Git remote (or point `DEPS` / `.gclient` `custom_deps` to your local `v8` clone).
2. In your `.gclient` file, override `src/v8`:
   ```python
   "custom_deps": {
     "src/v8": "https://your-git-host/your-org/v8.git@<commit-or-branch>",
   }
   ```
3. Run `gclient sync` and build `chrome` or `d8` with `gn` + `autoninja`.

---

## Verification Commands (Once Built with `gn` / `autoninja`)

Run Chrome or `d8` with the feature enabled:

```powershell
# V8 shell (d8)
out\x64.release\d8.exe --experimental-wasm-instruction-tracing your_test.js

# V8 shell using cpuid trace markers instead of default sscmark triple-nop
out\x64.release\d8.exe --experimental-wasm-instruction-tracing --wasm-trace-native=cpuid your_test.js

# Chromium
out\Default\chrome.exe --js-flags="--experimental-wasm-instruction-tracing"
```
