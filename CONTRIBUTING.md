# Contributing to sparsix

```sh
blood check
blood lint
blood test
blood test --seeds 16
blood bench
blood build sparsix.main -o sparsix
./sparsix demo
```

Keep `formats.blood`, `workloads.blood`, `autotune.blood`, and `emit.blood` pure (`needs {}`). Every new sparse format or workload must verify exactness (`err < 1e-12`) in `sparsix_tests.blood`.
