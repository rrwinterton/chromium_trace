# V8 WebAssembly Instruction Tracing Feature Documentation

## 1. Overview & Origin

This feature implements an experimental prototype of the WebAssembly **Instrument and Tracing** proposal using the **Code Metadata** custom section convention (`metadata.code.trace_inst`).

- **Upstream Specs**:
  - [instrument_tracing_Overview.md](./instrument_tracing_Overview.md) (`WebAssembly/instrument-tracing`)
  - [CodeMetadata.md](./CodeMetadata.md) (`WebAssembly/tool-conventions`)
- **Original V8 Implementation CL**: `https://crrev.com/c/3386604` (*Add prototype of Wasm Trace proposal*, merged 2022-07-13; archived in [cl_3386604_detail.json](./cl_3386604_detail.json) and [3386604_add_wasm_trace_prototype.patch](../patches/3386604_add_wasm_trace_prototype.patch))
- **Removal CL**: `https://crrev.com/c/8994511` (*[wasm] Remove unmaintained instruction-tracing prototype*, status `NEW` as of 2026-12-16; archived in [cl_8994511_detail.json](./cl_8994511_detail.json) and [8994511_remove_instruction_tracing.patch](../patches/8994511_remove_instruction_tracing.patch))

The feature allows a WebAssembly binary to attach `mark_id` (`u32`) trace markers to specific instruction byte offsets without altering WebAssembly execution semantics. When enabled, V8 emits native x64 trace-marker instruction sequences (`sscmark` triple-nop or `cpuid`) at those points in generated machine code so external hardware/simulator tracers (such as Intel SDE, Pin, or Simics) can start/stop tracing around annotated Wasm instructions.

---

## 2. Runtime Flags

1. **`--experimental-wasm-instruction-tracing`**
   - Defined in `v8/src/flags/feature-flags.h` (`WASM_FEATURE(instruction_tracing, "instruction tracing section")`).
   - Enables decoding of the `metadata.code.trace_inst` custom section and emission of trace-marker instructions during compilation.
   - In Chromium, pass via `--js-flags="--experimental-wasm-instruction-tracing"`.

2. **`--wasm-trace-native=<mode>`**
   - Defined in `v8/src/flags/flag-definitions.h` (default: `nullptr`).
   - Selects the native x64 code sequence emitted by `Assembler::emit_trace_instruction(Immediate markid)` in `v8/src/codegen/x64/assembler-x64.cc`:
     - **Default (`nullptr` or anything other than `"cpuid"` / `"int3"`)**: Emits an `sscmark` sequence (`pushq rbx`, `movl rbx, markid`, `0x64 0x67 nop nop nop`, `popq rbx`).
     - **`"cpuid"`**: Emits a `cpuid` sequence (`pushq rax/rbx/rcx/rdx`, `movl rax, 0x4711 | (markid << 16)`, `cpuid`, `popq rdx/rcx/rbx/rax`).
     - **`"int3"`**: Emits a breakpoint trap sequence (`pushq rbx`, `movl rbx, markid`, `int3`, `popq rbx`).

---

## 3. Binary Format (`metadata.code.trace_inst`)

Per [CodeMetadata.md](./CodeMetadata.md), trace markers are stored in a WebAssembly custom section named `metadata.code.trace_inst` (`kInstTraceSectionCode` in `v8/src/wasm/wasm-constants.h`):

```text
codemetadatasec(trace_inst) ::= section_0(codemetadatacontent(trace_inst))
codemetadatacontent(trace_inst) ::= n:'metadata.code.trace_inst' vec(codemetadatafunc)
codemetadatafunc ::= idx:funcidx vec(codemetadatainstance)
codemetadatainstance ::= funcpos:u32 size:u32v data:mark_id
mark_id ::= u32
```

- `funcpos`: Byte offset of the annotated instruction relative to the start of the function body.
- `codemetadatafunc` entries must appear in strictly increasing `funcidx` order, and `codemetadatainstance` entries in strictly increasing `funcpos` order.

---

## 4. V8 Architecture & Affected Files

The feature spans 29 files in `v8/v8` (as enumerated in CL `8994511`):

- **Flags & Constants**:
  - `src/flags/feature-flags.h`, `src/flags/flag-definitions.h`, `src/wasm/wasm-constants.h`
- **Module & Function Decoding**:
  - `src/wasm/wasm-module.h`, `src/wasm/wasm-module.cc` (`inst_traces` storage on `WasmModule`)
  - `src/wasm/module-decoder.cc`, `src/wasm/module-decoder-impl.h` (decodes `metadata.code.trace_inst`)
  - `src/wasm/function-body-decoder-impl.h` (invokes `TraceInstruction(decoder, mark_id)` at matching `funcpos` offsets)
- **Liftoff (Baseline Compiler, x64)**:
  - `src/wasm/baseline/liftoff-assembler.h`, `src/wasm/baseline/liftoff-compiler.cc`, `src/wasm/baseline/x64/liftoff-assembler-x64-inl.h`
- **TurboFan / Turboshaft (Optimizing Compiler)**:
  - `src/compiler/opcodes.h` (`IrOpcode::kTraceInstruction`), `src/compiler/machine-operator.{h,cc}`, `src/compiler/turbofan-typer.cc`, `src/compiler/verifier.cc`, `src/compiler/simplified-lowering-verifier.cc`
  - `src/compiler/turboshaft/operations.h` (`TraceInstructionOp`), `src/compiler/turboshaft/assembler.h` (`Assembler::TraceInstruction`), `src/compiler/turboshaft/value-numbering-reducer.h` (GVN opt-out)
  - `src/compiler/backend/instruction-selector.{h,cc}`, `src/compiler/backend/arm64/instruction-selector-arm64.cc`
  - `src/compiler/backend/x64/{code-generator-x64.cc,instruction-codes-x64.h,instruction-scheduler-x64.cc,instruction-selector-x64.cc}` (`kX64TraceInstruction`)
  - `src/wasm/turboshaft-graph-interface.cc`, `src/compiler/turboshaft/wasm-in-js-inlining-reducer-inl.h`
- **x64 Assembler & Disassembler**:
  - `src/codegen/x64/assembler-x64.{h,cc}` (`emit_trace_instruction`)
  - `src/diagnostics/x64/disasm-x64.cc`
- **Other**:
  - `experimental/redline/wasm/typing.cc`

---

## 5. Known Limitations

- x64-only in Liftoff and Turboshaft/TurboFan backend code generation (other architectures treat `TraceInstruction` as a no-op).
- Turboshaft uses `OpEffects().RequiredWhenUnused()` and opts out of GVN so markers are not eliminated or deduplicated, while still allowing surrounding optimizations (pure arithmetic near a marker may still be folded or reordered).
- No dedicated regression test suite in V8.
