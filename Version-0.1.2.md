### Documenting progress

- reducing the time on overlap function by storing the normalization constant on the ```GaussianBasisSets``` type.

**GOAL**: change the notation to wave functions and QC notations.

```julia
julia> @benchmark overlap(basis)
BenchmarkTools.Trial: 10000 samples with 1 evaluation.
 Range (min … max):  24.750 μs … 122.917 μs  ┊ GC (min … max): 0.00% … 0.00%
 Time  (median):     26.750 μs               ┊ GC (median):    0.00%
 Time  (mean ± σ):   27.311 μs ±   2.738 μs  ┊ GC (mean ± σ):  0.00% ± 0.00%

            ▅▇███▅▂▁
  ▁▁▂▂▁▁▂▂▄▇████████▇▇▇▆▆▅▄▄▃▃▃▃▃▃▃▃▃▃▃▂▂▂▂▂▂▂▂▁▂▁▁▁▁▁▁▁▁▁▁▁▁▁ ▃
  24.8 μs         Histogram: frequency by time         32.5 μs <

 Memory estimate: 23.22 KiB, allocs estimate: 1337.
```
```julia
BenchmarkTools.Trial: 10000 samples with 8 evaluations.
 Range (min … max):  3.599 μs …  17.026 μs  ┊ GC (min … max): 0.00% … 0.00%
 Time  (median):     4.021 μs               ┊ GC (median):    0.00%
 Time  (mean ± σ):   4.062 μs ± 422.517 ns  ┊ GC (mean ± σ):  0.00% ± 0.00%

       ▁▃▂▁▄▅▄▅▅▆▆▃▅▆▇▇█▇▇▆ ▄▂▁▁
  ▁▂▂▅▆██████████████████████████▇▆▆▇▆▆▆▅▅▅▄▃▃▃▃▃▂▂▂▂▂▂▂▂▂▂▂▁ ▅
  3.6 μs          Histogram: frequency by time        4.79 μs <

 Memory estimate: 2.91 KiB, allocs estimate: 37.
```

Now using ```CartesianIndices```:

```julia
julia> @benchmark overlap(basis)
BenchmarkTools.Trial: 10000 samples with 8 evaluations.
 Range (min … max):  3.229 μs …  1.822 ms  ┊ GC (min … max): 0.00% … 99.57%
 Time  (median):     3.412 μs              ┊ GC (median):    0.00%
 Time  (mean ± σ):   3.663 μs ± 18.186 μs  ┊ GC (mean ± σ):  4.95% ±  1.00%

    ▁▆█▃             ▁
  ▂▄████▆██▇▇█▆▆▄▃▃▄▆██▅▄▄▃▄▄▃▃▃▃▂▂▂▃▂▂▂▂▂▂▁▁▂▂▁▁▁▁▁▁▁▁▁▁▁▁▁ ▃
  3.23 μs        Histogram: frequency by time        4.14 μs <

 Memory estimate: 2.91 KiB, allocs estimate: 37.
```

### For HF:

```julia
julia> @benchmark attraction(basis, mol)
BenchmarkTools.Trial: 10000 samples with 1 evaluation.
 Range (min … max):  253.834 μs …  14.709 ms  ┊ GC (min … max): 0.00% … 97.89%
 Time  (median):     264.417 μs               ┊ GC (median):    0.00%
 Time  (mean ± σ):   270.959 μs ± 200.353 μs  ┊ GC (mean ± σ):  1.62% ±  2.47%

   ▇   ▁█▃▁
  ▅█▆▅▆████▇▇▆▅▅▄▃▃▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂▁▂▂▂▂▂▂▂▂▂▂▁▂▂▂▂▂▂ ▃
  254 μs           Histogram: frequency by time          348 μs <

 Memory estimate: 99.59 KiB, allocs estimate: 869.

```

```julia
@benchmark repulsion(basis, mol)
BenchmarkTools.Trial: 31 samples with 1 evaluation.
 Range (min … max):  158.202 ms … 177.439 ms  ┊ GC (min … max): 0.00% … 8.32%
 Time  (median):     161.730 ms               ┊ GC (median):    1.60%
 Time  (mean ± σ):   162.178 ms ±   3.636 ms  ┊ GC (mean ± σ):  1.51% ± 1.88%

            ▁█▃
  ▄▆▄▄▁▁▁▇▄▄███▁▁▁▁▄▁▁▁▁▁▁▁▁▁▁▄▁▁▁▁▁▁▁▁▁▄▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▄ ▁
  158 ms           Histogram: frequency by time          177 ms <

 Memory estimate: 52.20 MiB, allocs estimate: 334718.
```