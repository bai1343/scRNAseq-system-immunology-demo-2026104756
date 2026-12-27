# Revision 1 notes

## Purpose

This branch records the first round of revision analyses. It is kept separate from
the stable `main` branch so that the original submission version remains available.

## Changes in this revision

- Increased clustering resolution from 0.5 to 0.8 to inspect finer immune cell subsets.
- Updated the clustering resolution in `docs/analysis_notes.md` accordingly.
- Kept the current QC thresholds (including `percent.mt < 10`) and marker gene list unchanged.

## Updated parameters

```text
Resolution = 0.8
```

## Notes

This revision follows the workflow described in the tutorial: create a dedicated
branch, commit the revised analysis, and push the branch for review before merging.
