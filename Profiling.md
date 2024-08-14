The profiling technique involves the mapping of memory usage and allocations in the code. Instructions to profile this code are:

```Julia
using Profile
@profile myfunc()
```

And to save such results in a file, we have:

```Julia
open("/Users/leticiamadureira/OohataHuzinaga.jl/benchmarking/profile_08142024_1033AM.res", "w") do s
           Profile.print(IOContext(s, :displaysize => (24, 500)))
       end
```

<img width="797" alt="image" src="https://github.com/user-attachments/assets/e4500fc0-6bdb-4cc6-8806-81b459ee5fe3">
