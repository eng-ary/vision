# DATA CARD — What Changed?

**Version:** Milestone version — December 2026  
**Project:** Visual Scene Change Detection  
**Team:** Aryam Al-Fadhli and Farah Alshammari  
**Course:** CpE 433 — Computer Vision, Fall 2026/2027  
**Institution:** Kuwait University

## 1. Dataset Summary

This project uses pairs of photographs of the same scene captured at different times. The intended task is to identify objects that have appeared or disappeared between the two images.

**Input:** a before image and an after image.  
**Intended output:** a pixel-level change map with three classes: no change, added, and removed. Bounding boxes may also be generated from the predicted regions. Detecting moved objects is a stretch goal.

The current real-data collection contains 58 image-pair folders. The counts and annotation status below describe the current notebook evidence and are not the final dataset totals.

## 2. Motivation and Intended Use

The dataset supports an academic computer-vision project on visual scene change detection. Potential applications include checking changes in shared work areas, rental spaces, or store shelves, provided that photographs are collected in permitted spaces.

The system is intended to detect changes in objects and scenes. It is not intended for identifying or tracking people, and its output should not be used as the sole basis for safety-critical decisions.

## 3. Data Sources and Licensing

### 3.1 Team-Collected Real Photographs

The current notebook reports 58 real image-pair folders. The photographs were collected by the project team.

The current milestone evidence does not fully document camera/device models, capture dates, lighting conditions, or a verified mapping from pair IDs to physical locations. These details must be added from the team's collection records when available. Do not infer physical locations from folder names alone.

### 3.2 ChangeSim

The notebook contains code intended to prepare ChangeSim data, but the conversion is incomplete: the class-ID variables for new and missing objects remain unset in the current notebook.

The official GitHub repository contains an MIT License for its software. This does **not**, by itself, establish that the ChangeSim image and annotation files are also distributed under MIT.

**Dataset-file license status: NOT VERIFIED.** The applicable license and terms for the dataset files have not been independently confirmed. Until verified from the official dataset documentation or maintainers, do not claim a dataset license or redistribute the dataset. Record the exact license, source URL, access date, attribution requirements, and redistribution conditions here once confirmed.

## 4. Dataset Composition and Current Statistics

| Item | Current notebook status |
|---|---:|
| Real image-pair folders | 58 |
| Validation split | 26 pairs |
| Test split | 32 pairs |
| Validation alignment success | 23/26 (approximately 88%) |
| Median SIFT/RANSAC inliers | 491 |
| Validation pairs with masks | 2 in one status check; 3 in a later partial-evaluation cell — unresolved |
| Test pairs with completed masks | 0/32 reported |

The current collection is below the proposal targets of at least 90 real pairs overall and at least 60 pairs in the frozen test set.

Image-resolution distributions, object-instance counts per class, capture-condition distributions, and final counts of valid labeled samples have not yet been established. These statistics are intentionally not estimated or invented.

## 5. File Organization

Each image pair is intended to contain:

- `before.jpg` — earlier photograph.
- `after.jpg` — later photograph.
- `added.png` — mask for objects present only in the after image, when annotated.
- `removed.png` — mask for objects present only in the before image, when annotated.

The exact on-disk directory structure must be checked against the current project Drive before the dataset is released or shared.

## 6. Label Definitions and Annotation Process

The intended semantic classes are:

| Class ID | Meaning |
|---:|---|
| 0 | No change |
| 1 | Added |
| 2 | Removed |

Annotation is planned as manual labeling with assistance from the Segment Anything Model (SAM): SAM proposes a mask from a prompt, and a team member reviews and corrects it.

The project's labeling guideline is:

- **Added:** an object visible in the after image only.
- **Removed:** an object visible in the before image only.
- Ignore lighting changes, shadows, reflections, and people.
- Ignore regions smaller than 0.25% of the image.
- Record ambiguous cases rather than silently assigning uncertain labels.

The proposal planned for both team members to independently label 20 shared pairs to measure agreement. Completion of this agreement check is not confirmed by the current notebook evidence.

## 7. Preprocessing and Quality Checks

The current image-alignment pipeline:

1. Extracts SIFT features from both images.
2. Matches features between the before and after images.
3. Estimates a homography using RANSAC.
4. Warps the after image into the before-image coordinate frame.
5. Flags pairs with too few reliable inliers as `cannot align`.

The current validation alignment check succeeded on 23 of 26 pairs (approximately 88%), with a median of 491 inliers. Three pairs were flagged as alignment failures: A30, A47, and A58.

The notebook's perceptual-hash check reports zero near-duplicate pairs between the current validation and test folders. This check does not establish that the split is separated by physical location.

## 8. Splits and Leakage Control

The current notebook reports 26 validation pairs and 32 test pairs. The proposal requires splitting by physical location to reduce leakage.

The current folder identifiers alone do not prove that pairs from the same physical location are separated. A pair-ID-to-physical-location mapping must be checked before describing the split as location-disjoint.

The notebook currently sets `TEST_FROZEN = False`. A final file-level test manifest and SHA-256 digest have not yet been generated from the actual test files. Therefore, the test set is **not yet documented as frozen**. Once the correct test folder and split are confirmed, generate the manifest from the actual files, commit both the file list and digest, and do not change the test set afterward.

## 9. Known Gaps and Potential Biases

- Ground-truth masks are incomplete.
- The current test split has no completed masks according to the notebook.
- Some pairs fail SIFT/RANSAC alignment.
- Physical-location separation between splits has not been verified.
- Capture metadata and dataset-composition statistics are incomplete.
- ChangeSim conversion and class mapping are unfinished.
- The ChangeSim dataset-file license and terms have not been verified.
- Current validation metrics are provisional because ground-truth masks are incomplete.

Performance on locations, object types, lighting conditions, and viewpoints not represented in the collected data is unknown.

## 10. Privacy, Consent, and Ethics

Photographs should only be collected in spaces where the team has permission. Avoid capturing identifiable people or private information. Faces and vehicle license plates should be blurred in materials shared publicly where necessary.

The project is intended for academic research on scene changes, not personal identification or tracking. The dataset should not be used to infer personal behavior or identity.

## 11. Access and Versioning

The current project data are stored in the team's project Google Drive. The repository should document the approved method of access for the instructor without publicly exposing private photographs or restricted data.

**Dataset version:** milestone collection, December 2026.  
**Public redistribution:** not established for the team-collected photographs or ChangeSim dataset files; obtain the relevant permissions and verify the applicable terms before redistribution.

## 12. Updates Required After the Milestone

- Resolve the 2-versus-3 validation annotation-count discrepancy by checking the actual mask folders.
- Record capture metadata and physical-location mapping where available.
- Verify the official license and terms for ChangeSim dataset files.
- Complete the physical-location split check.
- Generate and commit the actual frozen test file list and SHA-256 digest.
- Update image, pair, and class counts after annotation is complete.
- Update this card whenever the dataset version, labels, or splits change.
