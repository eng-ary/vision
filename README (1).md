# What Changed? — CpE 433 Milestone Repository

This repository documents the milestone implementation for **What Changed?**, a before/after visual scene change localization project.

## Team
- Aryam Al-Fadhli
- Farah Alshammari

## Repository structure

```text
.
├── DATA_CARD.md
├── README.md
├── test_set_files.txt
├── test_set_sha256.txt
└── notebooks/
    └── WhatChanged_Final_PartialMasks_Improved.ipynb
```

## Dataset

The notebook expects the team dataset to be available in Google Drive with this structure:

```text
Vision/
├── real/
│   ├── A1/
│   │   ├── before.jpg
│   │   ├── after.jpg
│   │   ├── added.png       # when annotated
│   │   └── removed.png     # when annotated
│   └── ...
└── splits/
    ├── val.txt
    └── test.txt
```

The dataset images and masks are not included in this repository. The team must provide access through an authorized shared location. Do not publish images until privacy, consent, and redistribution permissions have been checked.

## Environment and execution

1. Open `notebooks/WhatChanged_Final_PartialMasks_Improved.ipynb` in Google Colab.
2. Mount Google Drive.
3. Set `ROOT` in the notebook to the project folder that contains `real/` and `splits/`. The notebook's data loader expects `real/` and `splits/val.txt`, `splits/test.txt`.
4. Run the notebook cells in order. The notebook installs/imports its dependencies and loads pretrained DINOv2 weights when required.
5. Run the validation baseline sections to reproduce the trivial image-difference baseline and the pretrained DINOv2 threshold and linear-probe evaluations.

The notebook uses SIFT and RANSAC for image alignment. The trivial baseline uses aligned grayscale image differences, Otsu thresholding, and morphological cleanup. The pretrained baseline uses frozen DINOv2 patch features; it includes a threshold-based Added localization method and independent Added/Removed linear probes.

## Latest detailed class-aware partial-label validation results

The latest run reported:

| Method | Added IoU | Removed IoU | Mean IoU | Instance F1@0.5 |
|---|---:|---:|---:|---:|
| Trivial baseline | 0.276 | 0.000 | 0.138 | 0.016 |
| DINOv2 threshold | 0.387 | 0.000 | 0.194 | 0.027 |
| DINOv2 linear probes | 0.144 | 0.163 | 0.154 | 0.005 |

Added and Removed metrics use different eligible subsets (7 and 8 validation pairs, respectively). The selected validation subset contains no pair with positive masks for both classes. These are preliminary partial-label validation results, not complete-coverage scores over all validation pairs. A separate notebook summary produced a conflicting aggregate linear-probe mean IoU of 0.655; it is not treated as the headline result until its aggregation and evaluation subset are reconciled.

No test-set performance is reported here. Do not tune thresholds or select models using the frozen test set.

## Verify the frozen test manifest

From the repository root, run:

```bash
sha256sum -c test_set_sha256.txt
```

The checksum verifies the exact contents of `test_set_files.txt`. It does not hash the image files themselves. The manifest lists the 32 test pair IDs and expected relative paths for their before and after images. Keep this file and its hash unchanged after the milestone.

## Reproducibility note

The notebook was run in Google Colab. Exact package versions, GPU model, and execution time were not recorded in the available milestone outputs; they should not be inferred from this README.
