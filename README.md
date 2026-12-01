# Helpify

Project repository organized around Chapter 4 modules. See `docs/` for the technical specification, test plan, labeling guide, and dataset documentation.

## Project structure

- `src/` — real-time, training, and evaluation modules
- `configs/` — experiment and real-time engine configuration
- `scripts/` — data pipeline, evaluation, leakage checks, and real-time runner
- `tests/` — unit/integration tests and reference feature-extractor comparisons
- `docs/` — technical specification, test plan, labeling guide, dataset documentation

Changes to `main` should be introduced only through reviewed pull requests. Configure branch protection in GitHub Settings to enforce this rule.