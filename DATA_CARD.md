# DATA CARD — What Changed?

**Version:** Milestone documentation draft, Fall 2026/2027  
**Project:** Visual Scene Change Detection  
**Team:** Aryam Al-Fadhli and Farah Alshammari  
**Course:** CpE 433 — Computer Vision

## 1. Dataset Summary

The project dataset consists of real before/after photographs intended for detecting objects added to or removed from a scene. Each sample is an image pair showing the same location at different times.

The intended task output is a pixel-level mask and bounding boxes for changed regions, with the classes **no change**, **added**, and **removed**.

## 2. Motivation and Intended Use

The dataset supports an academic computer-vision project on visual scene change detection. Potential applications include checking changes in shared work areas, rental spaces, or store shelves, where image collection is permitted.

The system is intended to detect changes in objects and scenes. It is not intended for identifying or tracking people, and it should not be used as the sole basis for safety-critical decisions.

## 3. Data Sources and Licensing

### 3.1 Team-Collected Real Photographs

The current notebook reports 58 real image-pair folders. The photographs are collected by the project team. Detailed capture metadata—such as camera/device models, capture dates, lighting conditions, and physical-location identifiers—has not been fully documented in the current milestone evidence and should be added from the team's collection records.

### 3.2 ChangeSim

The notebook contains code intended to prepare ChangeSim data. The conversion is not complete in the current notebook: the class-ID variables for new and missing objects remain unset.

**License status: NOT YET VERIFIED.** The exact official license and terms of use have not been established from the current project evidence. Do not state a license name or redistribute the dataset until the official source has been checked. Once verified, record the exact license name, version (if any), source URL, access date, and any attribution or redistribution conditions here.

## 4. Dataset Composition and Current Statistics

| Item | Current status |
|---|---:|
| Real image-pair folders | 58 |
| Validation split | 26 pairs |
| Test split | 32 pairs |
| Validation alignment success | 23/26 (approximately 88%) |
| Median SIFT/RANSAC inliers | 491 |
| Validation pairs with masks | 2 in one notebook check; 3 in a later partial-evaluation cell — verify |
| Test pairs with completed masks | 0/32 reported |

The current dataset is below the proposal targets of at least 90 real pairs overall and at least 60 frozen test pairs from 6 or more locations.

Image resolution distributions, object-instance counts per class, capture-condition distributions, and the final count of valid labeled samples have not yet been summarized.

## 5. File Organization

Each pair is intended to contain:

- `before.jpg` — earlier photograph.
- `after.jpg` — later photograph.
- `added.png` — mask for objects present only in the after image, when applicable.
- `removed.png` — mask for objects present only in the before image, when applicable.

The exact on-disk directory structure should be confirmed against the final dataset before release.

## 6. Label Definitions and Annotation Process

The intended semantic classes are:

| Class ID | Meaning |
|---:|---|
| 0 | No change |
| 1 | Added |
| 2 | Removed |

Annotation is manual with assistance from the Segment Anything Model (SAM). A team member prompts SAM, reviews the proposed mask, and corrects it as needed.

The proposal's labeling guideline defines:

- **Added:** an object visible in the after image only.
- **Removed:** an object visible in the before image only.
- Ignore lighting changes, shadows, reflections, people, and tiny regions smaller than 0.25% of the image.
- Record ambiguous cases rather than silently assigning uncertain labels.

The proposal planned that both members independently label 20 shared pairs to measure agreement. Completion of that agreement study has not been confirmed in the current notebook evidence.

## 7. Preprocessing and Quality Checks

The current image-alignment pipeline:

1. Extracts SIFT features from both images.
2. Matches features between the before and after images.
3. Estimates a homography using RANSAC.
4. Warps the after image into the before-image coordinate frame.
5. Flags pairs with too few reliable inliers as “cannot align.”

The current validation alignment check succeeded on 23 of 26 pairs (approximately 88%), with a median of 491 inliers. Three pairs were flagged as failures: A30, A47, and A58.

The notebook reports zero near-duplicate pairs between the current validation and test folders in its perceptual-hash check. This does not by itself establish location-disjoint splitting.

## 8. Splits and Leakage Control

The current notebook reports 26 validation pairs and 32 test pairs. The proposal requires splitting by physical location.

The current folder identifiers alone do not prove that pairs from the same physical location are separated. A mapping from pair IDs to physical locations must be checked before claiming a location-disjoint split.

The notebook currently sets `TEST_FROZEN = False`. The final file-level test manifest and SHA-256 hashes have not been generated from the actual dataset files. The test set must be frozen before final evaluation and must not be used for model tuning.

## 9. Known Limitations and Potential Biases

- Ground-truth masks are incomplete.
- The test split currently has no completed masks.
- Some pairs fail SIFT/RANSAC alignment.
- The physical-location split has not been verified.
- Capture metadata and dataset composition statistics are incomplete.
- ChangeSim conversion and class mapping are unfinished.
- The ChangeSim license/terms have not been verified.
- Current validation metrics are provisional because of incomplete ground truth.

Performance on locations, object types, lighting conditions, and viewpoints not represented in the collected data is unknown.

## 10. Privacy, Ethics, and Access

Photographs should only be collected in spaces where the team has permission. Avoid capturing identifiable people or private information. Faces and vehicle license plates should be blurred in materials shared publicly where necessary.

The project is intended for academic research on scene changes, not personal identification or tracking.

The current project data are stored in the team's project Google Drive. The final repository should document access restrictions and the approved method of sharing any permitted data.

## 11. Updates Required Before Final Release

- Confirm the exact number of annotated validation pairs.
- Record capture metadata and physical-location mapping where available.
- Verify the official ChangeSim license and terms.
- Complete the location-based split check.
- Generate and commit the actual frozen test file list and SHA-256 hashes.
- Update all dataset counts after annotation is complete.
