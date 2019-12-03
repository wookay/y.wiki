### Plots
```
using PackageCompiler
packages = (:Plots, )
blacklist = [:Rmath, :StatsFuns, :Gtk]
PackageCompiler.compile_incremental(packages..., blacklist=blacklist)
```

```
#=
PackageCompiler/src/pkg.jl

function package_toml(package::Symbol)
    # ...

    # Resolve the Manifest after adding the new packages to the Project
    run_julia("""
    using Pkg
    Pkg.resolve()
    Pkg.instantiate()
    pkg"dev FFMPEG"
    pkg"dev Gtk"
    pkg"dev StatsFuns"
    """, project = precompile_toml)
    precompile_toml, snoopfile
end
=#
```