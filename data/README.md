# Dataset setup

TerraNav AI uses the AI4Mars dataset, focusing on Mars 2020 (M2020) NAV annotations.

Do **not** commit the original dataset archive, extracted images, masks, or generated manifests to this repository. The archive is large and may have separate dataset terms.

## Google Drive layout used by the Colab notebooks

```text
MyDrive/
└── TerraNav-AI/
    └── data/
        ├── raw/
        │   └── AI4Mars.zip
        └── processed/
            ├── clean_nav_dataset.csv
            ├── validated_nav_dataset.csv
            ├── images/
            ├── masks/
            ├── resized_images/
            └── resized_masks/
```

The notebooks use paths rooted at `/content/drive/MyDrive/TerraNav-AI/data/`. Generated filenames may vary depending on which cells have been run.

## NAV label mapping

| Mask value | Meaning |
|---:|---|
| 0 | Soil |
| 1 | Bedrock |
| 2 | Sand |
| 3 | Big rock |
| 255 | Unlabeled (ignore during training) |

Review the dataset's official terms, version, and attribution requirements before downloading or redistributing AI4Mars. This repository contains code and instructions, not the dataset.
