# Development notes

## Purpose

The `dev` branch is used for new analyses that are not yet ready for the stable
`main` branch.

## Planned extensions

The current demo contains two R scripts. Future development will add:

- `03_integration_clustering.R`: integration of multiple samples and batch correction.
- `04_cell_annotation.R`: immune cell annotation using canonical marker genes.
- `05_cellchat_analysis.R`: cell-cell communication analysis for immune cell subsets.
- `06_plot_figures.R`: publication-quality figure generation.

## Development rules

- Keep `main` stable and only merge reviewed changes from `dev`.
- Record all adjusted parameters in `docs/analysis_notes.md`.
- Do not upload large sequencing data or large Seurat objects.
- Use clear commit messages for each change.
