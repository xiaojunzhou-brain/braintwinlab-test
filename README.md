# BrainTwinLab-Test

DK-based model validation and exploratory experiments.

This is a workflow scaffold only. Scientific functions, sweep runners, machine-learning
pipelines and study-specific batch scripts are not implemented yet. They will be
added after the corresponding scientific choices are specified.

## Scope

- Models: ReducedWongWang and AdExMean.
- Existing dataset: `$WORK/TVB-autism-tvboptim/DK_data`.
- Core computation: sibling `BrainTwinLab`, imported as `braintwinlab`.
- Draft plotting/discussion: sibling `BrainTwinLab-ExpAna/BrainTwinLab-Test`.
- Final reusable paper code and analysis: this repository.

## Structure

```text
basic/                   Study task workflow
pair/                    Study task workflow
configs/                 Study model/network/protocol configuration records
scripts/                 Future submission and orchestration scripts
notebooks/               Curated explanatory notebooks
analysis/                Final paper figures, tables and analysis code
paths.env.example        Existing data and future output locations
WORKFLOW.md              Planned inputs, operations and outputs
```

## Start here

1. Read `WORKFLOW.md` and inspect the existing results before scheduling new work.
2. Edit/source `paths.env.example` to identify the actual dataset and result locations.
3. Specify the next task, parameters and expected output before implementing it.
4. Use the public BrainTwinLab API for computation; keep disease/experiment choices here.

No raw data or existing results are moved into this repository. Paths are examples,
not evidence that old outputs use the current core's network/config conventions.
