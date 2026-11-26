# Liver & Liver-Tumor Segmentation with a Swin-UNet (PyTorch)

A compact Swin-UNet (6.83 M parameters) trained from scratch in **49.3 minutes** on a 4 GB GTX 1650 to segment the liver and liver tumors in CT slices (LiTS-based slice dataset, 131 patients, 58,638 slices). The data are split **by patient** (92 train / 13 val / 26 test).

## Test results (26 unseen patients)

| Class | Level | Dice | IoU | Precision | Recall | Specificity |
|---|---|---|---|---|---|---|
| Liver | pooled pixels | 0.8335 | 0.7146 | 0.8099 | 0.8586 | 0.9958 |
| Liver | per patient (n=26) | 0.831 ± 0.073 | 0.717 ± 0.103 | 0.819 ± 0.091 | 0.852 ± 0.092 | 0.995 ± 0.004 |
| Tumor | pooled pixels | 0.5824 | 0.4108 | 0.5900 | 0.5750 | 0.9993 |
| Tumor | per patient (n=24) | 0.352 ± 0.290 | 0.252 ± 0.232 | 0.407 ± 0.345 | 0.383 ± 0.284 | 0.999 ± 0.001 |

Pixel accuracy 99.23 % (balanced accuracy 80.98 %), tumor ROC-AUC 0.967, AP 0.572, 46 slices/s, 1.95 GB peak GPU memory.
Tumor performance depends strongly on lesion size (slice Dice: 0.02 for tiny → 0.59 for large tumors); see `outputs/figures/fig13_tumor_size_analysis.png`.

## Contents

| Path | What it is |
|---|---|
| `liver_tumor_swin_unet.ipynb` | Clean notebook (data decoding, split, model, training, evaluation, all figures) |
| `liver_tumor_swin_unet_executed.ipynb` | Same notebook with the outputs of the full run |
| `outputs/figures/` | All figures (PNG 300 dpi + PDF) |
| `outputs/tables/` | CSV / LaTeX result tables |
| `outputs/results.json` | Machine-readable summary |
| `outputs/checkpoints/swin_unet_best.pt` | Best trained weights |

## Data (not included)

Download the LiTS slice dataset (Kaggle `litsdataset2`) and place the `images/` and `masks/` folders next to the notebook (or run on Kaggle). Mask grey values are normalised per slice (tumor slices: liver 127 / tumor 255; liver-only slices: liver 255); the notebook decodes them into background / liver / tumor.

## Run

```bash
pip install torch opencv-python scipy pandas matplotlib tqdm jupyter
jupyter notebook liver_tumor_swin_unet.ipynb
```

Set `TRAIN_BUDGET_MIN` in the config cell; the number of epochs is chosen automatically from a speed benchmark. The first run builds a slice cache (a few minutes, ~7 GB in `outputs/cache/`, git-ignored).

## Reference

Structure inspired by the Kaggle notebook *Swin-UNet liver tumor segmentation* (user `hassanikram`). Swin-UNet: Cao et al., ECCV Workshops 2022. LiTS: Bilic et al., Medical Image Analysis 84 (2023) 102680.
