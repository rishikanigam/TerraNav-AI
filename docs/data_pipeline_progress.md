# Data pipeline progress

This document records completed work in the initial TerraNav AI data phase. It describes notebook work and validation steps, not model-training results.

## Completed workflow

1. **Dataset inspection and label discovery**
   - Inspected the merged AI4Mars archive and Mars 2020 directory structure.
   - Identified NAV labels: soil, bedrock, sand, big rock, and unlabeled pixels.
2. **Image-mask pairing**
   - Developed pairing and audit logic for NAV masks and rover images.
   - Investigated ambiguous, unmatched, and duplicate candidates rather than assuming every filename match was valid.
   - Prepared a clean image-mask pairing manifest.
3. **Data visualization**
   - Visualized sample rover images alongside semantic masks.
   - Inspected terrain labels and computed class pixel distributions.
4. **Preprocessing**
   - Validated image and mask paths and dimensions.
   - Extracted validated image-mask pairs.
   - Created 512 × 512 resized images and masks.
   - Checked mask values to ensure categorical labels remained valid.
5. **PyTorch input pipeline**
   - Verified a sample training batch with images shaped `[8, 3, 512, 512]` and masks shaped `[8, 512, 512]`.
   - Image tensors use `float32`; mask tensors use `int64`.
   - Terrain classes use IDs 0–3; 255 is the ignore label.

## Current status

The data preparation and input-pipeline milestones are complete according to the notebook checks performed during development. The next planned milestone is a four-class U-Net segmentation baseline.

No U-Net training, model accuracy, IoU score, or navigation performance is claimed at this stage.

## Repository notebooks

The current notebook sequence is:

1. `01_ai4mars_dataset_audit.ipynb` — initial dataset structure audit.
2. `01_ai4mars_nav_dataset_preparation.ipynb` — NAV label identification and image-mask pairing.
3. `02_ai4mars_nav_dataset_visualization.ipynb` — sample visualization and class distribution.
4. `03_ai4mars_nav_dataset_preprocessing.ipynb` — validation, extraction, and resizing.
5. `04_ai4mars_nav_training_testing.ipynb` — train/test split and PyTorch input-pipeline checks.

See [../notebooks/README.md](../notebooks/README.md) for run instructions.
