# Workflow

## Existing inputs

- Dataset root: `$WORK/TVB-autism-tvboptim/DK_data`.
- Existing results: inspect the actual `results/` tree and subject parameter directories.
- Participant/covariate files: identify the relevant existing study files before analysis.
- Models: ReducedWongWang and AdExMean.

## Planned operations

1. Inspect the DK connectome and any existing outputs before recomputing.
2. Basic validation: run each model, inspect state/activity/BOLD time series and FC, and check finite values, units and sampling.
3. Vary selected parameters and build response maps to identify useful dynamical regimes. Record simulation duration, transient, seeds and observation definition.
4. Pair validation: explicitly construct directed network edges, normalize each brain, choose interaction alpha and delay, and decide whether to use proxy nodes.
5. Vary Qi for AdExMean or Ji for ReducedWongWang, as well as interaction alpha. Compare IBS across configurations and seeds.
6. Inspect candidate operating ranges; keep exploratory choices separate from disease-study conclusions.

## Core interfaces to reuse

- `load_default_config(model)`: starting model configuration; validate/record study-specific settings before computation.
- `infer_subject(config, dataset_root, subject)`: individual inference.
- `simulate_single(...)`: single-subject forward simulation.
- `NetworkDefinition` / `save_network(...)`: explicit final weights, millisecond delays and subject-region mappings.
- `simulate_network(...)`: caller-prepared network simulation, including selected stimulus protocols.

Only the interfaces required by this study will be used. The workflow above does
not imply these study-specific implementations or job submission scripts exist yet.

## Output handling

Keep large generated data under explicit `$WORK` paths. Preserve existing outputs
until their provenance and conventions have been checked. Record model/core version,
configuration, subject or pair, condition, seeds and observation definition for new runs.
Develop temporary plots under BrainTwinLab-ExpAna; move final reproducible analysis
code into this repository's `analysis/` directory.
