# Notebooks

The notebooks follow the data workflow in order and are designed for Google Colab. They expect the AI4Mars archive and generated files to be stored in Google Drive.

| Order | Notebook | Purpose |
|---|---|---|
| 01 | `01_ai4mars_dataset_audit.ipynb` | Initial archive and dataset structure audit |
| 02 | `02_ai4mars_nav_dataset_preparation.ipynb` | NAV label inspection, image-mask matching, pairing audit, and clean manifest creation |
| 03 | `03_ai4mars_nav_dataset_visualization.ipynb` | Visual inspection of rover images and NAV masks; terrain class pixel distribution |
| 04 | `04_ai4mars_nav_dataset_preprocessing.ipynb` | Pair validation, extraction, resizing to 512 × 512, and mask-label validation |

## Running in Colab

1. Open a notebook in Google Colab.
2. Mount Google Drive when prompted.
3. Confirm that the archive is at `/content/drive/MyDrive/TerraNav-AI/data/raw/AI4Mars.zip`.
4. Run the notebook cells in order.

Keep the original dataset, extracted images and masks, generated manifests, and model artifacts outside Git.

## NAV class IDs

| ID | Class |
|---:|---|
| 0 | Soil |
| 1 | Bedrock |
| 2 | Sand |
| 3 | Big rock |
| 255 | Unlabeled / ignore |

The preprocessing workflow prepares 512 × 512 inputs. Images use bilinear resizing; categorical masks use nearest-neighbor resizing.
