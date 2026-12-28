<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg" />
    <img alt="sparsix" src="assets/logo.svg" width="520" />
  </picture>
</p>

<p align="center">
  <strong>Zero-dependency structured sparsity compiler and live zero-skipping SpMV engine (CSR / BSR-4x4 / 2:4 N:M Tensor Core) written 100% in <a href="https://github.com/anomalyco/blood">Blood</a>.</strong>
</p>

<p align="center">
  <a href="https://github.com/Uhudsavasindankacanokcu2/sparsix/actions/workflows/ci.yml"><img src="https://github.com/Uhudsavasindankacanokcu2/sparsix/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/language-Blood%20v0.0.26-e11d48.svg" alt="Blood v0.0.26" />
  <img src="https://img.shields.io/badge/binary-344%20KB-10b981.svg" alt="344 KB native binary" />
</p>

---

Scientific PDE matrices, block-sparse attention maps, power-law graphs, and pruned LLM weights are 50% to 96% zeros, yet dense matrix engines multiply every zero. `sparsix` compiles matrices into **CSR**, **BSR-4x4** (block-sparse 4x4 tiles), and **2:4 N:M** (Ampere/Hopper Tensor-Core packed bitmap) formats, automatically selects the smallest lossless format for each workload, proves numerical exactness (`err < 1e-12`), benchmarks real wall-clock SpMV speedup vs dense execution, and emits **Blood**, **Rust**, **C99**, **WGSL**, **JSON**, or **SVG** scorecards.

<p align="center">
  <img src="assets/sparsity-scorecard.svg" alt="sparsix sparsity compression and speedup scorecard" width="760" />
</p>

## Why Blood

- **Pure matrix and compiler core (`needs {}`)**: `formats.blood`, `workloads.blood`, `autotune.blood`, and `emit.blood` declare zero side effects. Only `main.blood` provides `std.sys.Host`.
- **Zero-allocation CSR dot path**: `sparsix_tests.blood` enforces `@budget(max_heap_allocs: 0)` on `csr_row_dot`.
- **Seeded property testing and virtual FS**: `blood test --seeds 16` verifies lossless SpMV across randomized seeds via `(seed: u64, mut t: std.Tape)`, and SVG export is tested offline under `provide { std.sys.MemFs }`.
- **344 KB standalone native binary**: Zero external dependencies and ~2.0 MiB peak RSS.

## Live Demo Output

Measured on Apple Silicon (`blood build sparsix.main -o sparsix && ./sparsix demo`):

```text
sparsix v1.0.0 | Structured Sparsity Compiler (CSR / BSR-4x4 / 2:4 N:M in Blood)
================================================================================
[banded-fem] (pde, 128x128, 96.13% zeros) Finite-Element Banded Stiffness Matrix
  format : csr | 128 KiB -> 7 KiB (16.13x compression)
  speed  : 15.58x live SpMV speedup (643us -> 41us) | verify=PASS (err=0.0)

[block-attn] (ml, 128x128, 87.89% zeros) Block-Sparse 4x4 Transformer Attention
  format : bsr-4x4 | 128 KiB -> 16 KiB (7.94x compression)
  speed  : 10.45x live SpMV speedup (639us -> 61us) | verify=PASS (err=6.168054334484533e-16)

[pruned-llm] (ml, 128x128, 50.00% zeros) 2:4 Structured Pruned LLM Weight Matrix
  format : semi-2:4 | 128 KiB -> 68 KiB (1.88x compression)
  speed  : 1.72x live SpMV speedup (647us -> 377us) | verify=PASS (err=0.0)

[powerlaw-graph] (graph, 128x128, 94.33% zeros) Power-Law Graph Adjacency Matrix
  format : csr | 128 KiB -> 11 KiB (11.24x compression)
  speed  : 10.72x live SpMV speedup (552us -> 51us) | verify=PASS (err=0.0)

[conv-toeplitz] (signal, 128x128, 94.69% zeros) Sparse 1D/2D Toeplitz Convolution
  format : csr | 128 KiB -> 10 KiB (11.96x compression)
  speed  : 12.76x live SpMV speedup (579us -> 45us) | verify=PASS (err=0.0)

[jacobian-ode] (physics, 128x128, 96.14% zeros) Stiff ODE Sparse Jacobian Operator
  format : csr | 128 KiB -> 7 KiB (16.16x compression)
  speed  : 16.10x live SpMV speedup (567us -> 35us) | verify=PASS (err=0.0)

================================================================================
Total storage: 768 KiB -> 122 KiB (6.29x) | All 6 verified: true
```

## Benchmarks (`blood bench`)

```text
name                             median ns/iter  p95 ns/iter  peak RSS
----------------------------------------------------------------------
sparsix.bench_spmv_bsr4_attn              826.0       1204.7   2.0 MiB
sparsix.bench_spmv_csr_banded             501.7        504.7   2.1 MiB
sparsix.bench_spmv_dense_banded          8487.3       8700.3   1.9 MiB
bench: 3 benchmarks (-O3)
```

In `-O3`, CSR SpMV on the `128x128` banded FEM matrix runs in **501.7 ns/iter** vs **8,487.3 ns/iter** for dense SpMV (**16.9x speedup**).

## Quickstart

```sh
git clone https://github.com/Uhudsavasindankacanokcu2/sparsix.git
cd sparsix
blood check
blood lint
blood test
blood test --seeds 16
blood build sparsix.main -o sparsix
./sparsix demo
./sparsix analyze block-attn --n 128 --emit wgsl
./sparsix analyze banded-fem --n 128 --svg sparsity.svg
```

## Architecture

| File | Role | Effects |
|---|---|---|
| `formats.blood` | `DenseMat`, `CsrMat`, `Bsr4Mat`, and `Semi24Mat` encoders, byte calculators, and SpMV kernels | Pure (`needs {}`) |
| `workloads.blood` | 6 sparse workloads (`banded-fem`, `block-attn`, `pruned-llm`, `powerlaw-graph`, `conv-toeplitz`, `jacobian-ode`) | Pure (`needs {}`) |
| `autotune.blood` | Lossless format auto-selector, numerical verifier, and live `std.perf.now_ns()` SpMV benchmarker | Pure (`needs {}`) |
| `emit.blood` | Codegen for Blood, Rust, C99, WGSL, JSON, and dark-theme SVG sparsity scorecards | Pure (`needs {}`) |
| `main.blood` | CLI (`demo`, `analyze`, `workloads`, `version`) | `provide { std.sys.Host }` |
| `sparsix_tests.blood` | 6 unit/property/`@budget`/`MemFs` tests + 3 `std.perf.Bencher` benchmarks | Test / Bench |

## License

MIT. See [LICENSE](LICENSE).
