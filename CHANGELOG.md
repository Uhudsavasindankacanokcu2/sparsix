# Changelog

## v1.0.0 (2026-12-29)

- Initial release written 100% in Anomaly's Blood (`v0.0.26`) with zero external dependencies.
- Lossless `CSR`, `BSR-4x4` block-sparse, and `2:4` structured N:M Tensor-Core matrix representations + live SpMV engines with `@budget(max_heap_allocs: 0)` verified CSR row-dot hot path.
- Auto-selector across 6 real sparse workloads (`banded-fem`, `block-attn`, `pruned-llm`, `powerlaw-graph`, `conv-toeplitz`, `jacobian-ode`) with numerical equivalence verification and live `std.perf.now_ns()` benchmarking.
- Codegen for Blood, Rust, C99, WGSL, JSON, and dark-theme SVG sparsity scorecards.
