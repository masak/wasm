# WebAssembly 1.0 (MVP)

[Bringing the Web up to Speed with WebAssembly](https://people.mpi-sws.org/~rossberg/papers/Haas,%20Rossberg,%20Schuff,%20Titzer,%20Gohman,%20Wagner,%20Zakai,%20Bastien,%20Holman%20-%20Bringing%20the%20Web%20up%20to%20Speed%20with%20WebAssembly.pdf),
PLDI 2017.

* **Core types**: `i32`, `i64`, `f32`, `f64`
* **Linear memory**: Single 32-bit addressable memory space
* **Control flow**: `block`, `loop`, `if`, `br`, `br_if`, `br_table`, `call`,
  `call_indirect`
* **Memory operations**: Load/store with various sizes and alignments
* **Variables**: Local and global variables (immutable globals only in 1.0)
* **Modules**: Binary format with imports/exports

# WebAssembly 2.0

WebAssembly 2.0 bundled several proposals that had reached standardization:

| Feature | Description |
|---------|-------------|
| **Bulk Memory Operations** | `memory.copy`, `memory.fill`, `memory.init`, `data.drop` for efficient memcpy/memset |
| **Fixed-Width SIMD (128-bit)** | 236 new vector instructions (`v128` type) for data-parallel workloads |
| **Reference Types** | `funcref` and `externref` as opaque first-class references; multiple tables |
| **Multi-Value** | Functions, blocks, and instructions can return multiple values |
| **Sign-Extension Instructions** | Direct sign-extension without memory load (`i32.extend8_s`, etc.) |
| **Non-Trapping Float-to-Int Conversions** | Saturating conversions that don't trap on overflow |
| **Mutable Globals Import/Export** | Allow globals to be mutable when imported/exported |

# WebAssembly 3.0

WebAssembly 3.0 represents the next standardized bundle:

| Feature | Description |
|---------|-------------|
| **Garbage Collection (WasmGC)** | Standardized; shipped in Chrome 119, Firefox 120, Safari 18.2 |
| **Memory64** | 64-bit memory addressing (theoretical 16 EB limit) |
| **Multiple Memories** | Single module can declare multiple linear memories |
| **Exception Handling** | First-class `try`/`catch`/`throw` with `exnref` type |
| **Tail Calls** | Proper tail call optimization for functional languages |
| **Typed Function References** | More precise function reference types |
| **Relaxed SIMD** | Additional SIMDD instructions with hardware-dependent behavior |
| **JavaScript String Builtins** | Direct JS string primitive access without glue code |
| **Custom Text Format Annotations** | Metadata annotations in text format |
| **Deterministic Profile** | Defined subset for deterministic execution |

# Proposals in the pipeline

The WebAssembly standardization process uses a 5-phase model (similar to TC39)
where proposals typically need two independent implementations to advance to
Phase 4, ensuring features are mature before being frozen into a major spec
version.

As of early 2025, these proposals are active but not yet in a major spec
version:

## Phase 4 (Standardization):

* **Threads** (Atomics + SharedArrayBuffer)
* **JS Promise Integration (JSPI)** &mdash; synchronous Wasm calling async Web
  APIs
* **Web Content Security Policy** &mdash; `wasm-unsafe-eval` directive

## Phase 3 (Implementation):

* **ESM Integration** &mdash; `import` wasm modules directly as ES modules
* **Stack Switching** &mdash; Continuations for async/await, coroutines,
  generators
* **Wide Arithmetic** &mdash; 128-bit integer operations
* **Custom Page Sizes** &mdash; Non-64KB memory pages
* **Compact Import Section** &mdash; Smaller binary encoding

## Phase 2 (Spec text available):

* **Compilation Hints** &mdash; Branch hinting for better optimization
* **JS Primitive Builtins** &mdash; Access to JS primitives beyond strings
* **Relaxed dead code validation** &mdash; More permissive validation

## Phase 1 (Feature proposal):

* **Component Model** &mdash; Cross-language composition with WIT interfaces
* **Flexible Vectors** &mdash; Variable-width SIMD (beyond 128-bit)
* **Shared-Everything Threads** &mdash; New threading model with shared memory
* **Memory Control** &mdash; finer-grained memory management
* **Half Precision** &mdash; `f16` support
* **Type Reflection for JS API** &mdash; Query type information

# Stalled, Rejected, or Subsumed Proposals

The WebAssembly process has seen several proposals evolve or merge:

## Subsumed/Evolved:

* **"Host Bindings" (2017)** &rarr; Evolved into **Reference Types** (2018)
  &rarr; Further evolved into **Web IDL Bindings** concepts, eventually feeding
  into the Component Model
* **Original Exception Handling** &rarr; Replaced by **Exception Handling with
  `exnref`** &mdash; the original approach was adjusted to add the `exnref`
  value type to address  issues with exception identity and specification
  complexity

## Effectively Stalled/At Risk:

* **Type Reflection for WebAssembly JavaScript API**: May lack a champion, and
  may need updates to reflect changes from other proposals
* **Web IDL Bindings**: The 2019 approach for efficient Web API binding;
  largely superseded by Reference Types andd Component Model work

