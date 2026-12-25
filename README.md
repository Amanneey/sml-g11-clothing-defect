# Clothing Defect Detection on Second-Hand Garments

Statistical Machine Learning project, Group 11. YOLO26s detector with a YOLO11s baseline for four defect classes: `stain`, `hole_or_tear`, `loose_seam`, `faded_or_bleeding`.

## Repository layout

| Path | Content |
|---|---|
| `Notebook_SML_Kaggle.ipynb` | Data preparation, training and evaluation |
| `configs/` | Training arguments of each run |
| `data/labels.zip` | Bounding-box labels (`class x_center y_center width height`, normalized; ids 0–3 follow the class order above) |
| `data/folds_k5_seed42.json` | Garment-grouped split |
| `results/` | Evaluation tables and figures |

## Data

1,900 images of 950 garments with 293 boxes (stain 152, loose_seam 75, hole_or_tear 51, faded_or_bleeding 15). 257 images have at least one box.
Split (fold 0, seed 42, by garment): train 1,216 / validation 304 / test 380.

The images come from the *Clothing Dataset for Second-Hand Fashion* (Nauman, F., 2024, Version 3, Zenodo, https://doi.org/10.5281/zenodo.13788681), licensed under CC BY 4.0. This project uses a subset of those images. The bounding-box annotations and data split were prepared by the authors.

## How to run

1. Open the notebook on Kaggle with a T4 GPU and Internet enabled.
2. Set `BASE_URL` in the configuration cell to this repository's release, which holds `annotation_1900.zip`, `semua_gambar.zip` and `folds_k5_seed42.json`.
3. Run all cells.

The published notebook downloads its inputs from the release; the original runs downloaded the same files from private cloud storage. Training and evaluation code is unchanged. Results can differ slightly between GPU sessions.

## Results (test set, mean ± SD)

| Configuration | Seeds | mAP@0.5 | mAP@0.5:0.95 | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| YOLO11s default | 3 | 0.027 ± 0.007 | 0.010 ± 0.002 | 0.069 ± 0.065 | 0.070 ± 0.063 | 0.067 ± 0.058 |
| YOLO26s default | 3 | 0.024 ± 0.012 | 0.008 ± 0.004 | 0.048 ± 0.083 | 0.006 ± 0.010 | 0.010 ± 0.018 |
| YOLO26s modified | 3 | 0.059 ± 0.024 | 0.024 ± 0.017 | 0.470 ± 0.460 | 0.088 ± 0.063 | 0.114 ± 0.072 |
| Oversampling | 1 | 0.067 | 0.028 | 0.455 | 0.088 | 0.147 |
| 960 px | 1 | 0.006 | 0.002 | 0.000 | 0.000 | 0.000 |

mAP is computed by Ultralytics. Precision, recall and F1 use a confidence threshold chosen on validation data and IoU 0.5.

## Limitations

Detection performance is low. The test set has few boxes (for example, 2 for `faded_or_bleeding`), so per-class figures are very noisy. Only one fold was evaluated. The combined 960 px + oversampling run and the optional ablation group were not run.

## License

Code: AGPL-3.0 (see `LICENSE`). Images: CC BY 4.0, as stated above.

#Contributors 
- Ekkel Giant Levi Hutasoit (5003241108)
-
- Jadyne Vincentia Ulibasa (5003241151)
- Irshad Arzuaman (5003241198)
