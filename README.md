# NwauCore

## Maintenance direction

`NwauCore` is the earlier package name. The registered package is
[`NationalWeightedActivityUnitWrapper.jl`](https://github.com/edithatogo/NationalWeightedActivityUnitWrapper.jl),
and ongoing wrapper development is being consolidated in
[`dapane/providers/mchs/julia-binding`](https://github.com/edithatogo/dapane/tree/main/providers/mchs/julia-binding).
The [owning Conductor track](https://github.com/edithatogo/dapane/tree/main/providers/mchs/conductor/tracks/julia_monorepo_consolidation_20261101)
records the compatibility and registry handoff gates.

This repository remains available for existing direct-Git consumers. Its UUID,
module name, source and historical tags are unchanged. New shared-wrapper work
should be proposed in Dapane's MCHS provider; a necessary fix for an existing `NwauCore` consumer
must still preserve that consumer's contract.

The registered package and the monorepo candidate are **not interchangeable**:
they currently differ in return values, keyword arguments and supported Julia
versions. Do not replace an installed package or repin a consumer merely because
the code has moved. Keep the current exact dependency revision until that
consumer passes the migration checks. This notice does not archive the repository
or redirect Julia's registry.

`NwauCore` is a small Julia wrapper for the MCHS/NWAU command boundary.
It validates the input CSV, assembles the CLI invocation, and returns the generated output path.
The package does not implement the calculation formulas itself.

## Purpose

`NWAU` refers to the National Weighted Activity Unit workflow used by the surrounding tooling.
`Core` is used here to indicate that this package is only the thin orchestration layer around that workflow, not the full calculator implementation.

## Minimal usage

```julia
using NwauCore

output_csv = calculate("acute";
    input_csv = "path/to/input.csv",
    output_csv = "path/to/output.csv",
    year = 2025,
    params_dir = "path/to/params",
)
```

Convenience wrappers are also available:

- `calculate_acute`
- `calculate_ed`
- `calculate_non_admitted`
