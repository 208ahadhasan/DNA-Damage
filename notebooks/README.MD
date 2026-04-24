## How to Reproduce Figures and Tables

This section lists, for each **paper figure/table**, which notebook and outputs to use.

---

### 1. Grading (CNN + morphometrics)

#### Figure G-F1 — ROC/PR curves (morphometrics vs CNN vs fusion)

- **Notebook:** `notebooks/03F_vis_v2.ipynb`
- **Inputs:**
  - `experiments/grading/cnn_baseline_v2/cnn_predictions_v2.csv`
  - `experiments/grading/fusion_morpho_cnn_v2/fusion_predictions_v2_full.csv`
- **Outputs:**
  - ROC: `experiments/grading/fusion_morpho_cnn_v2/figs/roc_test_morpho_cnn_fusion_v2.png`
  - PR:  `experiments/grading/fusion_morpho_cnn_v2/figs/pr_test_morpho_cnn_fusion_v2.png`

#### Figure G-F2 — Calibration curves (CNN vs fusion)

- **Notebook:** same `03F_vis_v2.ipynb` (calibration cell)
- **Inputs:** same as G-F1
- **Outputs:**
  - `experiments/grading/fusion_morpho_cnn_v2/figs/calibration_test_cnn_fusion_v2.png`

#### Figure G-F3 — Confusion matrices (thr=0.5 and ~90% specificity)

- **Notebook:** same `03F_vis_v2.ipynb` (confusion-matrix cells)
- **Inputs:** same as G-F1
- **Outputs:**
  - `experiments/grading/fusion_morpho_cnn_v2/figs/cm_test_cnn_thr05_v2.png`
  - `experiments/grading/fusion_morpho_cnn_v2/figs/cm_test_cnn_spec90_v2.png`

#### Figure G-F4 — Decision-curve (net benefit vs treat-all / treat-none)

- **Notebook:** `notebooks/03H_cnn_decision_curve_v2.ipynb`  
  *(your DCA notebook that saved `decision_curve_test_cnn_v2.png`)*
- **Inputs:**
  - `experiments/grading/cnn_baseline_v2/cnn_predictions_v2.csv`
- **Outputs:**
  - `experiments/grading/cnn_decision_curve_v2/figs/decision_curve_test_cnn_v2.png`
  - CSV: `experiments/grading/cnn_decision_curve_v2/decision_curve_test_cnn_v2.csv`

#### Figure G-F5 — CNN risk–coverage curve (optional / Supplement)

- **Notebook:** `notebooks/03H_cnn_risk_coverage_v2.ipynb`
- **Inputs:**
  - same CNN predictions as above
- **Outputs:**
  - CSV: `experiments/grading/cnn_risk_coverage_v2/risk_coverage_cnn_test_v2.csv`
  - *(if you saved a PNG, its path will appear in the global index notebook)*

#### Figure G-F6 — Grad-CAM / XAI montages (TP/TN/FP/FN panels)

- **Notebook:** `notebooks/03I_cnn_xai_v2.ipynb`
- **Outputs (examples, see global index):**
  - `experiments/grading/cnn_xai_v2/figs/gradcam_grid_test_tp_tn_fp_fn_masked_v1.png`
  - Per-type 4-up panels under `experiments/grading/cnn_xai_v2/gradcam_*_4examples.png`

#### Figure G-F7 — Morphometric faithfulness plots

- **Notebook:** `notebooks/03J_faithfulness_v2.ipynb`
- **Outputs (per-feature binned curves):**
  - `experiments/grading/cnn_faithfulness_v2/faithfulness_binned_percent_DNA_tail_test_v2.png`
  - `experiments/grading/cnn_faithfulness_v2/faithfulness_binned_otm_test_v2.png`
  - `experiments/grading/cnn_faithfulness_v2/faithfulness_binned_tail_length_px_test_v2.png`
  - `experiments/grading/cnn_faithfulness_v2/faithfulness_binned_tail_area_px_test_v2.png`
  - `experiments/grading/cnn_faithfulness_v2/faithfulness_binned_head_area_px_test_v2.png`

#### Figure G-F8 — End-to-end demo (seg → morphometrics → CNN)

- **Notebook:** `notebooks/05B_end_to_end_demo_v2.ipynb`
- **Inputs:**
  - `experiments/grading/grading_manifest_labeled_v2.csv`
  - `experiments/inference_cache_v1/test/per_comet.csv`
  - `experiments/grading/cnn_baseline_v2/cnn_predictions_v2.csv`
- **Output:**
  - `experiments/grading/figs/end_to_end_demo_two_comets_v4.png`

---

### 2. Grading Tables (G-T1 … G-T4)

All created in **`notebooks/03Z_tables_helper_v2.ipynb`**.

- **Table G-T1 — Grading cohorts (train/val/test prevalence)**
  - CSV:  `experiments/grading/tables_v2/table_g1_grading_cohorts_v2.csv`
  - LaTeX: `experiments/grading/tables_v2/table_g1_grading_cohorts_v2.tex`

- **Table G-T2 — Ablation: morphometrics vs CNN vs fusion**
  - CSV:  `experiments/grading/tables_v2/table_g2_grading_ablation_v2.csv`
  - LaTeX: `experiments/grading/tables_v2/table_g2_grading_ablation_v2.tex`

- **Table G-T3 — CNN operating points (0.5 / 0.9 / 0.95 spec)**
  - CSV:  `experiments/grading/tables_v2/table_g3_cnn_operating_points_v2.csv`
  - LaTeX: `experiments/grading/tables_v2/table_g3_cnn_operating_points_v2.tex`

- **Table G-T4 — Calibration summary (AUC/AUPRC/Brier/ECE)**
  - CSV:  `experiments/grading/tables_v2/table_g4_calibration_summary_v2.csv`
  - LaTeX: `experiments/grading/tables_v2/table_g4_calibration_summary_v2.tex`

---

### 3. Segmentation & Morphometrics (Supplement)

Here we reference the **segmentation report + robustness + tool-agreement** notebooks; exact filenames may differ, but the outputs are indexed in your global index notebook.

#### Figure S-F1 — Segmentation ROC/PR and pixel-metrics

- **Notebook:** your strict-eval segmentation report notebook (Attn-UNet @832).  
- **Outputs (see global index, stage = `segmentation`):**
  - ROC/PR curves under `experiments/segmentation/report_pack_v1/`
  - Best/worst montages, pixel classification report figures.

#### Figure S-F2 — Robustness to pre-analytical shifts

- **Notebook:** your 04A segmentation robustness notebook (brightness/contrast/noise/blur).
- **Outputs:**
  - Robustness figure(s) in `experiments/segmentation/report_pack_v1/`  
  - Table **`table_robustness`** (indexed in global index; stage = `segmentation`).

#### Figure S-F3/S-F4 — Tool agreement vs OpenComet

- **Notebook:** tool-agreement / 7c_v3 final report notebook.
- **Outputs:**
  - Scatter: `experiments/segmentation/report_pack_v1/figs/tool_agreement_scatter_yolo_cal_vs_opencomet_v2.png`
  - Bland–Altman: `experiments/segmentation/report_pack_v1/figs/tool_agreement_blandaltman_yolo_cal_vs_opencomet_v2.png`
- **Table S-T2 — Tool-agreement summary (RMSE/MAE/Bias/CCC)**
  - CSV: id `table_tool_agreement` (see global index; stage = `segmentation`).

---

### 4. Global Index Notebook

- **Notebook:** *global index* (the one that builds `fig_df` and `table_df`, e.g. `04Z_global_index_v2.ipynb`).
- **Purpose:**
  - Shows every stored figure (`fig_df`) with `id`, `stage`, and relative path.
  - Shows every stored paper table (`table_df`), including segmentation robustness & tool-agreement.
- Use this notebook to:
  - Quickly locate any PNG/CSV when writing the Results section.
  - Extend this mapping if you add new “if we have energy” analyses later.

