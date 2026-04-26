# Release Cadence Rule

Portfolio-wide release cadence for stabilized repositories (`gnn_cancer`, `multi_omics_analysis_suite`, `cancer_genomics_analysis_suite`):

- **Monthly patch release** (`vX.Y.Z`) for bug fixes, CI/security hardening, and dependency updates.
- **Quarterly minor release** (`vX.Y.0`) for additive features and structural improvements.
- **Major release** (`vX.0.0`) only for breaking API/CLI/behavior changes with migration notes.

## Required release checklist

1. CI green on protected default branch.
2. Security scans pass with enforced gates.
3. Changelog updated.
4. Tag and GitHub release notes published.
