## Figure & CSV map — Comet grading + robustness (v2)

### Segmentation: tool agreement + robustness
- **Fig S1 – Our morphometrics vs OpenComet (scatter, 4 panels)**  
  Notebook: `02E_morphometrics_report_pack.ipynb`  
  File: `experiments/segmentation/report_pack_v1/figs/tool_agreement_scatter_yolo_cal_vs_opencomet_v2.png`  
  CSV: `experiments/segmentation/report_pack_v1/tool_agreement_pairs_v2.csv`

- **Fig S2 – Bland–Altman plots (4 panels)**  
  Notebook: `02E_morphometrics_report_pack.ipynb`  
  File: `experiments/segmentation/report_pack_v1/figs/tool_agreement_blandaltman_yolo_cal_vs_opencomet_v2.png`  
  Summary CSV: `experiments/segmentation/report_pack_v1/tool_agreement_summary_v2.csv`

- **Fig S3 – Segmentation robustness bar plot (test Dice by stress)**  
  Notebook: `04A_seg_robustness_v2.ipynb`  
  File: `experiments/segmentation/report_pack_v1/figs/seg_robustness_test_dice_v2.png`  
  (If a CSV summary was saved, it lives in the same folder; otherwise we can add one small cell.)

### Grading: CNN vs morphometrics vs fusion
- **Fig G1 – ROC curves (morpho vs CNN vs fusion, TEST)**  
  Notebook: `03F_vis_v2.ipynb`  
  File: `experiments/grading/fusion_morpho_cnn_v2/figs/roc_test_morpho_cnn_fusion_v2.png`

- **Fig G2 – PR curves (morpho vs CNN vs fusion, TEST)**  
  Notebook: `03F_vis_v2.ipynb`  
  File: `experiments/grading/fusion_morpho_cnn_v2/figs/pr_test_morpho_cnn_fusion_v2.png`

- **Fig G3 – Calibration curves (CNN vs fusion)**  
  Notebook: `03F_vis_v2.ipynb`  
  File: `experiments/grading/fusion_morpho_cnn_v2/figs/calibration_test_cnn_fusion_v2.png`

- **Fig G4 – Confusion matrix @0.5 (CNN, TEST)**  
  Notebook: `03F_vis_v2.ipynb`  
  File: `experiments/grading/fusion_morpho_cnn_v2/figs/cm_test_cnn_thr05_v2.png`

- **Fig G5 – Confusion matrix @90% specificity (CNN, TEST)**  
  Notebook: `03F_vis_v2.ipynb`  
  File: `experiments/grading/fusion_morpho_cnn_v2/figs/cm_test_cnn_spec90_v2.png`

### Grading: faithfulness & uncertainty
- **Fig F1a–F1e – Binned monotonicity (Tail %DNA, OTM, tail length, tail area, head area)**  
  Notebook: `03J_faithfulness_v2.ipynb`  
  Files: `experiments/grading/cnn_faithfulness_v2/faithfulness_binned_*_test_v2.png`  
  CSV: `experiments/grading/cnn_faithfulness_v2/faithfulness_correlations_test_v2.csv`

- **Fig U1 – Risk–coverage curve (CNN, TEST)**  
  Notebook: `03H_risk_coverage_v2.ipynb`  
  Files:  
    - PNG: in `experiments/grading/cnn_risk_coverage_v2/figs/`  
    - CSV: `experiments/grading/cnn_risk_coverage_v2/risk_coverage_cnn_test_v2.csv`

- **Fig D1 – Decision-curve analysis (CNN, TEST)**  
  Notebook: `03I_decision_curve_v2.ipynb`  
  Files:  
    - PNG: `experiments/grading/cnn_decision_curve_v2/figs/decision_curve_test_cnn_v2.png`  
    - CSV: `experiments/grading/cnn_decision_curve_v2/decision_curve_test_cnn_v2.csv`

### End-to-end demo
- **Fig E1 – End-to-end demo on two test comets (crop → morphometrics → CNN prob)**  
  Notebook: `05_end_to_end_demo_v1.ipynb`  
  (Last cell; save as a PNG from that cell if not already.)

