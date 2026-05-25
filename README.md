# Soil Organic Carbon Under Warming: Reproducible Pipeline

This repository provides a reproducible, modular workflow for quantifying soil organic carbon (SOC) responses to warming, from raw profile data and environmental covariates to matched-pair inference, forest-model training, meta-analysis, spatial projection, and final publication-ready outputs.

## Scope

The project is implemented as a modular R pipeline with explicit stage outputs, diagnostics, and publication-ready artifacts.

## What This Pipeline Does

- Harmonizes WoSIS profile data and engineers depth-layer SOC variables.
- Extracts profile-level covariates (WorldClim climate, landform, soil order, biome).
- Builds ambient-vs-warming matched profile pairs under configurable constraints.
- Trains tuned forest models (`ranger` backend) for SOC response prediction.
- Runs independent meta-analysis branches for:
  - SOC stock (`meta_stock`)
  - SOC content (`meta_content`, true branch)
- Produces spatial projection and absolute-loss proxy outputs.
- Generates manuscript-ready reports and figure tables.
- Produces a paper-parity figure set under `outputs/figures/paper_parity/`.

## Repository Structure

```text
Soil Organic Carbon/
|-- code/                         # Legacy/original scripts (reference)
|-- datasets/                     # Raw source datasets (immutable)
|-- config/
|   `-- paths.yml                 # Paths + matching/projection settings
|-- R/
|   `-- pipeline_functions.R      # Core stage implementations
|-- scripts/                      # Convenience runners
|-- data/
|   |-- interim/                  # Intermediate products
|   `-- processed/                # Pair tables, projection tables, training data
|-- outputs/
|   |-- models/                   # Saved model/meta artifacts
|   |-- tables/                   # Final tables and report markdown
|   |-- figures/                  # Final figures (standard + paper_parity)
|   `-- logs/                     # Stage summaries and diagnostics
|-- docs/
|   `-- RESEARCH_ARCHITECTURE.md
`-- _targets.R
```

## Implemented Pipeline Stages

- `stage_preprocess_wosis()`
- `stage_extract_profile_covariates()`
- `stage_feature_engineering()`
- `stage_pair_selection_scaffold()`
- `stage_pair_matching()`
- `stage_train_metaforest()` (includes `baseline_soc` in production features)
- `stage_meta_stock()`
- `stage_meta_content()` (independent SOC-content effect-size branch)
- `stage_meta_report()`
- `stage_meta_portfolio_text()`
- `stage_sensitivity()`
- `stage_comparison()`
- `stage_spatial_mapping()`
- `stage_absolute_loss()`
- `stage_projection_loss_report()`
- `stage_make_figures()` (standard figure outputs)

## Quick Start

1. Install dependencies (R 4.4+ recommended):
   - `install.packages(c("targets", "tarchetypes", "yaml", "ggplot2", "metafor", "ranger", "metaforest", "terra", "sf", "cowplot"))`
2. Check `config/paths.yml` for local dataset paths and matching settings.
3. Run full pipeline:
   - `Rscript scripts/run_all.R`

For iterative runs:

- Modeling/meta from existing pair matches: `Rscript scripts/run_modeling_stages_from_pairs.R`
- Projection/loss from existing model + scaffold: `Rscript scripts/run_spatial_projection_and_loss.R`
- Generalized pair matching: `Rscript scripts/run_pair_matching_generalized.R`

## Primary Deliverables

- Main integrated table: `outputs/tables/final_results_main_table.csv`
- Stock meta-analysis table: `outputs/tables/meta_stock_by_layer_warming.csv`
- Content meta-analysis table: `outputs/tables/meta_content_by_layer_warming.csv`
- Meta report: `outputs/tables/meta_analysis_report.md`
- Portfolio snippet: `outputs/tables/meta_portfolio_text.md`
- Projection/loss report: `outputs/tables/projection_loss_report.md`
- Supplement index: `outputs/tables/supplementary_outputs_index.md`

Standard figures:

- `outputs/figures/Fig_meta_pct_change_by_layer.png`
- `outputs/figures/Fig_absolute_loss_sum_by_layer.png`
- `outputs/figures/Fig_model_observed_vs_predicted.png`

Final figures:

- `outputs/figures/paper_parity/Fig2_paper_parity_soc_stock_content.png`
- `outputs/figures/paper_parity/Fig4_paper_parity_importance_validation.png`

## Reproducibility Notes

- Treat `datasets/` as read-only source-of-truth inputs.
- Generated artifacts live in `data/` and `outputs/` only.
- Use `outputs/logs/*.txt` as run audit trail and quick health checks.
- Legacy publication script remains in `code/`; production workflow lives in `R/pipeline_functions.R`.
