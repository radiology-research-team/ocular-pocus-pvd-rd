# Interpretable motion features for PVD vs RD on ocular point-of-care ultrasound

Code to reproduce the analysis in the manuscript *Interpretable Motion Features for Distinguishing
Retinal Detachment from Posterior Vitreous Detachment on Emergency Department Ocular Point-of-Care
Ultrasound* (under review).

> Author and affiliation details are omitted here for anonymized peer review.

This repository quantifies the dynamic sonographic signs used to distinguish posterior vitreous
detachment (PVD) from retinal detachment (RD) on B-mode ocular ultrasound cine clips. The
vitreoretinal membrane is segmented in every frame, interpretable per-clip features are computed
(membrane motion, geometry/tethering, static shape, reflectivity, and a deliberate size/brightness
baseline), and a small model ladder is evaluated once on the dataset's official held-out test split.

## Data

The analysis uses the public, de-identified **ERDES** ocular ultrasound video dataset
(Zenodo: https://doi.org/10.5281/zenodo.18644370). It is not redistributed here.

The notebooks expect the following layout on Google Drive (Colab):

```
MyDrive/erdes/
  clips.zip                 # ERDES clips
  splits.zip                # official splits (pvd_vs_rd/train.csv, val.csv, test.csv)
  erdes_metadata.csv        # clip metadata
  masks_labeled/            # SAM 2 ground-truth masks (produced by notebook 01)
  masks_unet_n180_fpc2/     # U-Net masks for all clips (produced by notebook 02)
  results/                  # feature tables, predictions, metrics (produced by notebook 03)
```

## Repository structure

```
notebooks/
  01_labeling_sam2.ipynb                     # SAM 2 interactive labeling app -> masks_labeled/
  02_unet_segmentation.ipynb                 # train U-Net on labels, segment all clips
  03_feature_extraction_classification.ipynb # features + model ladder + all statistics (main analysis)
  exploratory/
    04_deep_stacking.ipynb                   # deep video baseline + stacking (NOT in the manuscript)
requirements.txt
LICENSE
```

## Environment

Developed on Google Colab (GPU runtime). To install:

```bash
pip install -r requirements.txt
```

SAM 2 (notebook 01 only) is installed from source at runtime:

```bash
git clone https://github.com/facebookresearch/sam2.git
pip install -e sam2
# checkpoint: sam2.1_hiera_small.pt
```

## Reproduce

Run the notebooks in order. Each mounts Google Drive and reads/writes under `MyDrive/erdes/`.

1. **`01_labeling_sam2.ipynb`** — label ~180 training-split clips with SAM 2 (point prompts,
   propagated across the clip); writes ground-truth masks to `masks_labeled/`.
2. **`02_unet_segmentation.ipynb`** — train a ResNet-34 U-Net on the labels (10 frames/clip,
   320x320, BCE + Focal-Tversky, class-balanced sampling, 80/20 clip-level split, seed 0), then
   segment every frame of every clip into `masks_unet_n180_fpc2/`. Writes validation Dice to
   `results/`.
3. **`03_feature_extraction_classification.ipynb`** — the main analysis. Extracts the interpretable
   features, fits the M0–M5 model ladder on the official train+val pool, scores once on the official
   test split, and computes every statistic reported in the paper (bootstrap CIs, permutation tests,
   Holm-adjusted paired comparisons, univariate FDR, and the segmentation-noise robustness check).
   All feature tables, predictions, and metrics are saved to `results/` and are recomputable offline
   from the saved predictions.

`exploratory/04_deep_stacking.ipynb` trains a 3D-CNN video baseline and stacks it with the
handcrafted features. It is included for completeness and is **not part of the manuscript**; the
deep model's performance is not reported because the dataset lacks a patient identifier, so
within-patient effects on a clip-level split cannot be excluded.

## Reproducibility notes

- Splits are the dataset's **official** clip-level `train.csv` / `val.csv` / `test.csv`; the test
  split is scored exactly once.
- The dataset provides labels and splits at the clip level and does not release a patient
  identifier, so patient-level separation between development and test clips cannot be verified.
- Random seeds are fixed (segmentation split, cross-validation, bootstrap, permutations).
- Feature definitions are given in the manuscript's Supplementary Table S2.

## License

Code released under the MIT License (see `LICENSE`). The ERDES dataset is distributed by its
providers under its own license; see the Zenodo record.
