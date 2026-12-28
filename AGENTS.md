# AGENTS.md — OptimizationModels.jl

Provides a uniform Julia interface for optimization problems of the form $F(x) = \sum f_i(x)$
targeting batch (subset of component functions) and block (subset of coordinates) methods.

For any non-trivial change once `factory/` is added via git subtree, read and follow
`factory/AGENTS.md`.

## Commands

```bash
# Run all tests
julia --project=test test/runtests.jl

# Run a single test file
julia --project=test -e 'include("test/counters/counters.jl")'

# Build docs locally
julia --project=docs docs/make.jl
```

## Architecture & ecosystem direction
- Part of the `numoptim` ecosystem (`OptimizationModels.jl`, `OptimizationProblems.jl`,
  `OptimizationMethods.jl`). `OptimizationMethods.jl` is transitioning from `NLPModels.jl` to
  `OptimizationProblems.jl`; planned direction moves counters from problem structs into the
  `store` returned by `allocate`.
- **Layer 1 (`src/OptimizationModels.jl`):** `OptimizationProblem` abstract supertype,
  `FIELD_NAMESTYPES` (`name::String`, `counters::Dict{Symbol,Counter}`, `num_param::Int64`,
  `num_obs::Int64`), and `COUNTER_NAMES` (`:obj`, `:grad`, `:hess`, `:residual`, `:jacobian`).
- **Layer 2 (`src/counters/`):** `Counter` mutable struct (`batch_equivalent`, `block_equivalent`,
  `batch_total`, `block_total`), printing (`print_counters.jl`), and validation
  (`validate_counters.jl`).
- **Design-time validation (`src/validate.jl`):** call `validate(MyProblem)` when defining a
  concrete `OptimizationProblem` subtype.

## Test organization
- `test/runtests.jl` reads `test/test.txt` and `include`s each listed relative path in order.
- Wrap every test file in its own module (e.g. `module TestCounters`) and register new files in
  `test/test.txt`.
