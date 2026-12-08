# What Changed? — Visual Scene Change Detection

**Course:** CpE 433 — Computer Vision, Fall 2026/2027  
**Department:** Computer Engineering Department, College of Engineering and Petroleum, Kuwait University  
**Team:** Aryam Al-Fadhli and Farah Alshammari

## 1. Project Overview

What Changed? compares two photographs of the same location taken at different times and identifies objects that have appeared or disappeared.

**Input:** a before image and an after image of the same place.  
**Intended output:** pixel-level masks and bounding boxes labeled as **added** or **removed**.

Detecting moved objects is a stretch goal. The system is designed to detect changes in objects and scenes, not to track people.

## 2. Current Dataset Status

The current notebook reports:

- **58** real image-pair folders.
- **26** validation pairs.
- **32** test pairs.
- SIFT/RANSAC alignment succeeded on **23/26** validation pairs (approximately **88%**), with a median of **491 inliers**.
- Three validation pairs were flagged as alignment failures: A30, A47, and A58.
- The notebook has an annotation-count discrepancy: one status check reports 2 annotated validation pairs, while a later partial-evaluation cell reports 3. This must be checked against the actual annotation folders.
- The current test split reports **0/32** pairs with completed masks.

These counts are the current notebook status, not a claim that the planned dataset targets have been reached. The proposal target was at least 90 real pairs overall and at least 60 pairs in the frozen test set.

## 3. Method Pipeline

1. Load the before/after image pair.
2. Extract SIFT features and match them between the images.
3. Estimate a homography using RANSAC.
4. Warp the after image into the before-image coordinate frame.
5. Flag pairs that do not have enough reliable inliers as **cannot align**.
6. Run the traditional and pretrained baselines.
7. Generate and inspect change predictions.

### 3.1 Traditional Baseline

The trivial baseline computes the absolute grayscale difference between aligned images, applies Otsu thresholding, and uses morphological operations to produce candidate changed regions.

### 3.2 Pretrained DINOv2 Baselines

**Patch-distance threshold:** frozen DINOv2 ViT-S/14 patch features are extracted from both aligned images. Cosine distance between corresponding patch features forms a change map. A threshold selected using real validation pairs converts the map into a change localization prediction. This threshold baseline localizes changes but does not independently classify them as added or removed.

**Linear probe:** the before feature, after feature, and their absolute difference are combined for each patch. A trained linear layer predicts three classes: no change, added, and removed. The patch logits are resized to image resolution to produce a per-pixel prediction map.

### 3.3 Siamese Model

The notebook implements a shared pretrained ResNet-34 encoder and a decoder that predicts three pixel classes. Training functions use class-weighted cross-entropy and Dice loss. The training pipeline is implemented, but completed ChangeSim conversion and trained Siamese results are not available in the current notebook output.

## 4. Preliminary Validation Results

| Approach | Mean IoU | Instance F1@0.5 |
|---|---:|---:|
| Trivial baseline | 0.023 | 0.034 |
| DINOv2 threshold | 0.010 | 0.025 |
| DINOv2 linear probe | 0.000 | 0.000 |

**Important:** These metrics are provisional. Most validation pairs do not have complete ground-truth masks, and the notebook itself warns that evaluation with empty ground-truth masks is not meaningful. Do not interpret these values as final model performance. No final test-set score is available.

## 5. Annotation

The intended class mapping is:

- `0` — no change
- `1` — added
- `2` — removed

Annotation is manual with assistance from the Segment Anything Model (SAM). SAM proposes masks from prompts; a team member reviews and corrects the result.

The proposal's labeling guideline excludes lighting changes, shadows, reflections, people, and regions smaller than 0.25% of the image. Added objects are annotated in the after image; removed objects are annotated in the before image.

## 6. ChangeSim Status

The notebook contains ChangeSim preparation code. The new/missing class IDs remain unset in the current notebook, so label conversion is not complete. The exact ChangeSim license and terms of use have not yet been verified. Do not redistribute ChangeSim data or claim a particular license until the official terms have been checked and recorded in `DATA_CARD.md`.

## 7. Test Set and Reproducibility Status

The current notebook sets `TEST_FROZEN = False`. The final file-level test manifest and SHA-256 hashes have not yet been generated from the actual dataset files.

The pair-folder names alone do not prove that the split is location-disjoint. A pair-ID-to-physical-location mapping must be checked before claiming location-based separation. The test set must remain untouched during model tuning.

When completed, add the frozen manifest to the repository (for example, `test_set_files.txt`) and document how its SHA-256 was generated. Do not create or commit a placeholder hash.

## 8. Running the Notebook

1. Open the project notebook in Google Colab.
2. Mount the Google Drive containing the project dataset.
3. Verify that the dataset paths in the notebook match the current Drive folder structure.
4. Run the notebook cells in order.
5. Review alignment diagnostics before interpreting baseline outputs.
6. Use a GPU runtime for deep-learning experiments where available.

The repository should record the exact notebook filename, required package versions, and any configuration values needed for reproducibility. Those environment details are not specified here because they must be taken from the final working notebook/runtime.

## 9. Repository Structure

A suggested structure is:

```text
What-Changed/
├── README.md
├── DATA_CARD.md
├── test_set_files.txt          # add only after the test set is actually frozen
├── notebooks/
│   └── WhatChanged.ipynb
├── src/
│   ├── alignment/
│   ├── baselines/
│   ├── models/
│   └── evaluation/
└── results/
    ├── metrics/
    └── examples/
```

## 10. Team Responsibilities

The proposal assigns:

- **Aryam Al-Fadhli:** labeling guideline, alignment, baselines, ablations, evaluation, and failure analysis.
- **Farah Alshammari:** ChangeSim training, SAM study, and demo.
- **Both members:** collecting and labeling real photographs.

The detailed milestone task allocation should be updated if the team changes these responsibilities.

## 11. Current Limitations and Next Steps

- Resolve the 2-versus-3 validation annotation count discrepancy.
- Complete more validation annotations and the test annotations.
- Verify physical-location mapping and split separation.
- Generate the actual frozen test file list and SHA-256 hashes.
- Verify ChangeSim class mapping and official license/terms.
- Complete ChangeSim conversion and Siamese training, if permitted and feasible.
- Run real-validation fine-tuning as a separately reported sim-to-real experiment.
- Complete the planned ablations and failure analysis after valid evaluation data are available.
- Add final model details and limitations to a model card when training results exist.
