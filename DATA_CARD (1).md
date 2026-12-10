# DATA CARD: What Changed? Real Scene Change Dataset

**Version:** Milestone dataset snapshot, December 10, 2026  
**Project:** What Changed?  
**Course:** CpE 433 Computer Vision, Kuwait University  
**Team:** Aryam Al-Fadhli and Farah Alshammari

## 1. Summary

This dataset contains 58 real before and after photograph pairs for pixel level scene change localization. The task is to identify regions that were **Added** or **Removed** between two photographs of a scene. The current split contains 26 validation pairs and 32 frozen test pairs.

## 2. Motivation and Task

The dataset supports research on visual scene change detection. The input is an earlier photograph (`before.jpg`) and a later photograph (`after.jpg`). The intended output is a pixel mask identifying Added and Removed regions. The project uses the label convention `0 = unchanged/background`, `1 = Added`, and `2 = Removed` during evaluation and prediction.

The current milestone evaluates the Added and Removed classes separately because annotation availability is incomplete. It does not claim reliable detection of every kind of object motion, camera movement, or scene rearrangement.

## 3. Sources and Licenses

The working dataset is the team's real image-pair collection stored in the project `real/` directory. The current project records identify 58 pair folders (`A1` through `A58`). No public dataset source, external dataset version, or license is recorded in the available project files for this real subset. The team must add the original collection source and any applicable permissions or licenses before public redistribution. The images are not bundled in this repository.

## 4. Collection Process

The available project records establish that the data consists of real before and after photographs organized by pair ID. They do not document the camera devices, exact capture locations, dates, time of day, weather, or participant/photographer details. These details are therefore marked **not documented** rather than estimated. The team should add this information if it is available from the original collection records.

## 5. Composition and Statistics

| Item | Current count / information |
|---|---:|
| Real image pairs | 58 |
| Validation pairs | 26 |
| Frozen test pairs | 32 |
| Images per pair | 2 (`before.jpg`, `after.jpg`) |
| Total before/after images | 116 |
| Validation pairs with at least one readable positive class mask | 15 of 26 |
| Validation Added-scoreable pairs | 7 |
| Validation Removed-scoreable pairs | 8 |
| Validation pairs with positive masks for both classes | 0 |
| Test pairs with at least one readable positive class mask | 18 of 32 |
| Test pairs reviewed and recorded as no-target-change | 14 |
| Test pairs pending in the latest audit | 0 |

The dataset contains pixel masks rather than bounding-box instance annotations. A verified count of object instances per category and a complete resolution/condition inventory are not available in the current project records. The class coverage is incomplete and imbalanced; Added and Removed metrics use different eligible validation subsets.

## 6. Labeling

The Segment Anything Model (SAM) is used to assist mask creation. The resulting masks are subject to human review and correction. The expected mask files are `added.png` and `removed.png`. Added regions are represented in the after-image coordinate frame and Removed regions in the before-image coordinate frame; the image alignment step maps the after image into the before-image frame for comparison.

The annotation audit distinguishes positive masks, reviewed no-change cases, and unknown or pending annotations. A missing mask or an unreviewed blank mask is **not** treated as confirmed absence. For partial-label evaluation, an unannotated class is ignored for that class rather than counted as background. The available records do not provide a measured inter-annotator agreement score or a documented double-label quality sample.

## 7. Preprocessing and Cleaning

Images are loaded from each pair folder and resized only when their longest side exceeds 1024 pixels. The alignment pipeline extracts SIFT features, matches them, estimates a homography using RANSAC, and warps the after image into the before-image coordinate frame. In the latest validation diagnostic, alignment succeeded for 23 of 26 pairs (88%), with a median of 491 inliers. A30, A47, and A58 were flagged by the inlier check and require review. A complete count of removed corrupt, blurry, or duplicate images is not documented in the current records.

## 8. Splits and Leakage Control

The working split is 26 validation pairs and 32 test pairs. The test pair IDs and their before/after paths are recorded in `test_set_files.txt`; `test_set_sha256.txt` contains the SHA-256 digest of that manifest. The test split is frozen for this milestone and must not be used for model selection or threshold tuning.

The current audit shows that pair IDs are used as the folder identifiers. It does not establish that each pair represents a distinct physical location, and no location metadata file is available. Therefore, location-disjoint evaluation is **not claimed**. Near-duplicate checks should be run and documented before making stronger leakage-control claims.

## 9. Known Gaps and Biases

The dataset is small (58 pairs), has incomplete and uneven class annotations, and has no verified instance counts by category. Three validation pairs were flagged by the current alignment inlier check. Capture conditions and physical-location provenance are not documented in the available records. Performance outside the represented scenes and capture conditions is unknown.

## 10. Privacy, Consent, and Ethics

The current records do not document whether identifiable people, faces, license plates, private homes, or other sensitive information appear, nor do they include a consent or anonymization log. The team must inspect the images and confirm permission to share them before publishing any image data. The repository therefore does not include the photographs or masks.

## 11. Intended Use and Limits

The dataset is intended for academic experimentation on before/after visual scene change localization in CpE 433. It is not validated for safety-critical decisions, surveillance, or unsupervised real-world deployment. Results must be interpreted in light of the small sample size, partial labels, and alignment failures.

## 12. Access and Versioning

The dataset snapshot described here is the 58-pair project collection available to the team on December 10, 2026. The working notebook expects the data under a `real/` directory and split files under `splits/` (`val.txt` and `test.txt`). The image data is not included in this repository; access must be provided separately by the team through an authorized shared location. The frozen test manifest and its hash are committed at the repository root.
