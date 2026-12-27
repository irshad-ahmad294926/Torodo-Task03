# Task 3: Label Quality Audit and Clean-Up

## Dataset summary
- Training patches: **450**
- Annotation rows: **1050**
- Inspectors: A (450 labels), B (300 labels), C (300 labels).
- All available inspectors agree: **308/450 = 68.4%**.
- At least one disagreement: **142/450 = 31.6%**.

## Pairwise agreement

| Pair | Shared patches | Exact agreement | Cohen's kappa |
|---|---:|---:|---:|
| A-B | 300 | 85.0% | 0.798 |
| A-C | 299 | 64.9% | 0.538 |
| B-C | 150 | 80.7% | 0.744 |

Batch-level values are in `batch_agreement.csv`.

## Gold-label check
Pixel-level SHA-256 comparison found **6 exact train/gold duplicates**. Accuracy on those matched images only:

| Inspector | Matched labels | Correct | Accuracy |
|---|---:|---:|---:|
| A | 6 | 6 | 100.0% |
| B | 5 | 4 | 80.0% |
| C | 3 | 3 | 100.0% |

These are very small samples and should not be interpreted as reliable overall inspector accuracy. The gold set is not used to change labels.

## Main problem found: one-row shift in paper-entered records
Batches 7 and 8 have a striking alignment pattern. In both batches, A used `paper sheet, typed later`. A's label sequence matches C's label sequence one row later:
- Batch 7: **91.8%** match at offset +1, compared with **24.0%** direct same-row match.
- Batch 8: **87.8%** match at offset +1, compared with **12.0%** direct same-row match.

This is strong evidence of a one-row data-entry shift in A's paper records in batches 7 and 8. It is a process problem, not simply an inspector's visual error. Do not silently correct the rows without checking the original paper sheets; preserve an audit trail.

## Difficult-image review
Ten images were visually reviewed and labelled with a reason. See `10_picture_review.csv` and `10_difficult_patches_contact_sheet.png`. The judgements are a first-pass visual audit; ambiguous cases should be confirmed by a second trained reviewer.

## Rule to prevent recurrence (6 sentences)
Most disagreements arise when a faint stain is confused with clean cloth or when a horizontal bright slub is confused with a vertical dark broken end. A separate process error is visible in batches 7 and 8, where paper-entered labels appear shifted by one image row. The evidence is the very high match between A and C after a one-row offset, compared with low direct agreement. The team should stop using unverified paper transcription for production labels. If paper entry is unavoidable, a second person must check the first and last image IDs on every 50-patch sheet against the digital batch before upload. If either ID is wrong, the entire sheet must be reconciled against the original images before the labels are used for training.

## Scope note
This submission follows the **START-HERE.md certificate task**: agreement percentages, inspector comparison, ten image reviews, and a clear operational rule. It does not claim completion of the optional full README project (model training, 60-patch audit, clean-label retraining, and full memo).
