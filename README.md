# jbInf-08

Applied AI + computational biology projects focused on reproducibility, CI hardening, and deployable workflows.

## Top projects

- [biomarker_identifier](https://github.com/jbInf-08/biomarker_identifier): FastAPI + React biomarker analysis platform with strict CI/security gates and real-data test workflows.
- [multi_omics_analysis_suite](https://github.com/jbInf-08/multi_omics_analysis_suite): large multi-omics stack (API, workers, frontend, infra) with stricter release-readiness and dependency governance.
- [gnn_cancer](https://github.com/jbInf-08/gnn_cancer): PyTorch Geometric cancer modeling package with smoke-tested training path and script hygiene.

## Golden paths

### biomarker_identifier

```bash
git clone https://github.com/jbInf-08/biomarker_identifier.git
cd biomarker_identifier
cp production.env.example .env
docker compose up -d --build
```

### multi_omics_analysis_suite

```bash
git clone https://github.com/jbInf-08/multi_omics_analysis_suite.git
cd multi_omics_analysis_suite
pip install -e ".[dev]"
docker compose -f docker-compose.minimal.yml up -d
```

### gnn_cancer

```bash
git clone https://github.com/jbInf-08/gnn_cancer.git
cd gnn_cancer
pip install -e ".[dev]"
make train-smoke
```

## Current status

- Branch protection and required checks are enabled on stabilized repositories.
- Security/coverage gates are enforced in CI for flagship projects.
- Monthly health-trend artifacts are generated to track ongoing CI benchmark/security continuity.
- Release cadence policy is defined in [RELEASE_CADENCE.md](RELEASE_CADENCE.md).
