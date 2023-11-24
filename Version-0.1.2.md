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