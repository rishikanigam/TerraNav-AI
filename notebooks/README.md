# Notebooks

The notebooks are ordered by workflow and were developed for Google Colab. They expect AI4Mars data and generated manifests to be available in Google Drive.

| Notebook | Purpose | Status |
|---|---|---|
| [01_ai4mars_dataset_audit.ipynb](./01_ai4mars_dataset_audit.ipynb) | Initial AI4Mars archive and dataset audit | In repository |
| [02_dataset_preparation.ipynb](./02_dataset_preparation.ipynb) | NAV labels, image-mask pairing, pairing audit, and clean manifest preparation | Completed locally; upload pending |
| [03_data_visualization.ipynb](./03_data_visualization.ipynb) | Image/mask visualization and terrain pixel distribution | Completed locally; upload pending |
| [04_data_preprocessing.ipynb](./04_data_preprocessing.ipynb) | Pair validation, extraction, resizing, and mask-label checks | Completed locally; upload pending |

## Running in Colab

1. Open a notebook in Google Colab.
2. Mount Google Drive when prompted.
3. Update dataset paths if your Drive folder differs.
4. Run cells in order.

Large datasets, extracted images, masks, and generated training artifacts should remain outside Git.

## NAV class IDs

| ID | Class |
|---:|---|
| 0 | Soil |
| 1 | Bedrock |
| 2 | Sand |
| 3 | Big rock |
| 255 | Unlabeled / ignore |

The preprocessing workflow uses 512 × 512 inputs and categorical mask resizing.
