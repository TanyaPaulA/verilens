# VeriLens

AI-image forensics toolkit: detects AI-generated images, tests how well detection
survives compression and unseen generators, and explains results with heatmaps
and a sourced report.

**Status:** Phase 1 (baseline) done. Robustness study in progress.

## Phase 1: Baseline detector

**Data:** MD-SynReal12K (Mohammed, Ali, Ahmad; Mendeley Data, DOI 10.17632/pjd7shvdgr.1,
CC BY 4.0): 12,000 real and AI-generated images across faces, animals and objects.
The data is not included in this repo.

**Method:** frozen CLIP ViT-B/32 image embeddings + logistic regression.
Split: 15% of train held out for validation (stratified), original test set untouched.
6 real images that were actually PNG files were removed.

### Finding 1: the dataset has a compression shortcut
~99.6% of fake images share one JPEG quantization setting, while ~99.9% of real
images share a different one. A rule that only checks this setting scores
**99.7%** on the test set without looking at the image content.

### Finding 2: CLIP is not relying on that shortcut
I re-saved all images at random JPEG quality (40-95), independent of label, and
retrained.

| Model | Test accuracy | Test AUC |
|---|---|---|
| JPEG-setting rule (no ML) | 0.997 | n/a |
| CLIP + LogReg, raw images | 0.983 | 0.998 |
| CLIP + LogReg, normalized images | 0.982 | 0.998 |

Accuracy by domain (normalized): animals ~99%, objects ~98-99%, faces ~97%.

### Limits
- Single dataset with one generation style, so 98% here does not mean it will
  work on other generators. This is tested in Phase 2.
- CLIP resizes to 224x224, which may hide fine pixel-level traces.
- Results are leads, not proof.

![confusion matrices](results/phase1_confusion.png)
