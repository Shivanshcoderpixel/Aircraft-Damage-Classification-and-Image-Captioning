# Technologies Used

This file lists the main tools and libraries used in the aircraft damage classification and captioning notebook.

## Main stack

| Technology | How it is used |
|---|---|
| Python | Main language for the complete workflow. |
| TensorFlow / Keras | Builds, trains and evaluates the damage classifier. |
| VGG16 | Pretrained CNN used as a feature extractor. Its original classification head is removed. |
| PyTorch | Runs the pretrained BLIP image-captioning model. |
| Hugging Face Transformers | Loads BLIP's processor and generation model. |
| BLIP (`Salesforce/blip-image-captioning-base`) | Generates a caption or a more descriptive text for an aircraft image. |
| Pillow (PIL) | Opens images and converts them to RGB before sending them to BLIP. |
| NumPy | Handles arrays and model predictions. |
| Matplotlib | Displays sample images and training curves. |
| Jupyter Notebook | Environment used to run the project step by step. |

## Supporting tools

The notebook also uses Python modules such as `os`, `shutil`, `tarfile`, `urllib.request`, `zipfile`, `random` and `warnings` for dataset download, file handling, reproducibility and notebook output settings.

## Workflow

```text
Aircraft images
      |
      v
ImageDataGenerator
(resize and scale pixels)
      |
      v
VGG16 feature extractor
      |
      v
Keras classification layers
      |
      v
Dent / Crack prediction


Aircraft image
      |
      v
Pillow + BLIP Processor
      |
      v
Pretrained BLIP model
      |
      v
Generated caption or description
```

## Install dependencies

Run this from the project folder:

```bash
pip install -r requirements.txt
```

The notebook downloads the aircraft dataset and pretrained VGG16/BLIP weights when required. They are not included in this repository.
