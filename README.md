# advanced-macroeconomics

A shared repository for our group project in Advanced Macroeconometrics (replicating Boer & Rieth, *The Macroeconomic Consequences of Import Tariffs and Trade Policy Uncertainty*).

## Team & Git Workflow

Before editing or pushing code, please read our visual guide: **[GIT_WORKFLOW.md](GIT_WORKFLOW.md)**.

- **`main`** — shared official version (updated via Pull Requests only)
- **`merge-J`** — Julia (`julia-nunez`)
- **`merge-p`** — Paola (`paolagalher`)
- **`merge_T`** — Thea (`theabrt`)

## Repository Structure

- `Advanced_Macroeconometrics.Rproj` — RStudio project file (open this in RStudio so `here::here()` paths work automatically)
- `advanced_macroeconometrics_project.qmd` — main Quarto project report (EDA, data cleaning, methodology, and results)
- `data/raw/` — raw macroeconomic datasets (`GDP.csv`, `B235RC1Q027SBEA.csv`, OECD IMTS & Prices CSVs, `REER_database_ver19Nov2026.xls`, `tpu_web_latest.xlsx`)
- `.gitignore` — ignores rendered Quarto HTML/PDF outputs, RStudio temporary files, and macOS `.DS_Store`
- `GIT_WORKFLOW.md` — visual team workflow & troubleshooting guide
