# FNCE 2370 Team 7 replication

1. Place the instructor-supplied `Project_5_data_chs_main_global.parquet` in the repository root.
2. In a Python environment (we used Python 3.9), install dependencies with `python -m pip install -r requirements.txt` and select that environment as your Jupyter kernel.
3. From the repository root, run all cells in notebooks `00` through `06` in numeric order. Close each kernel before starting the next to free memory. The sampling diagnostic in notebook `03` uses seed 42.

The final submission file is [part_vi_predictions.parquet](part_vi_predictions.parquet). We added it manually to the repository root after running notebook `06`, which writes the generated Parquet and compressed CSV to `outputs/baseline/`. Use the `split` column to identify test forecasts.

## Report tables and figure

| Exhibit | Notebook | Output or source |
|---|---|---|
| Table 1 | 04 | `outputs/tables/chronological_split_summary.csv`, labeled counts for the common sample |
| Table 2 | 03 | Feature definitions and CHS (2008), Tables II–III |
| Table 3 | 05 | `outputs/baseline/chs_coefficients.csv`; published column from CHS (2008), Table III, final column |
| Tables 4, 6, 7 | 06 | `outputs/baseline/part_vi_test_comparison.csv` |
| Table 5 | 06 | `outputs/report/table_5_monthly_capture.csv` |
| Table 8 | 06 | `outputs/report/table_8_top_decile_calibration.csv` |
| Calibration detail | 06 | `outputs/report/calibration_deciles_all_models.csv` |
| Figure 1 | 06 | `outputs/report/figure_1_calibration_stability.png` |
| Table 9 | 05 | `outputs/baseline/regime_robustness.csv` |
| Table 10 | 05 | `outputs/baseline/complete_case_robustness.csv` |
