Aircraft Damage Classification and Image Captioning

A computer-vision project that combines aircraft surface-damage classification using VGG16 with image captioning using the pretrained BLIP vision-language model.

Project overview

The project has two connected but distinct components:

1. Damage classification — VGG16: A convolutional neural network based on ImageNet-pretrained VGG16 classifies aircraft images into two dataset categories: dent and crack.

2. Image captioning and prompt-guided description — BLIP: The pretrained Salesforce/blip-image-captioning-base model generates a natural-language description of an input aircraft image. The notebook uses different text prompts for its caption and descriptive-summary modes.

The VGG16 model is used as a frozen feature extractor. A custom dense classification head is trained on top of it. The image pipeline resizes images to 224 × 224 pixels and rescales pixel values to the [0, 1] range.

Important: The BLIP component is a pretrained general-purpose image-captioning model. The “summary” mode is prompt-guided 
generation from the same model; it is not a separately trained summarization model.

Workflow

Aircraft Damage Dataset
          |
          v
 Image loading and preprocessing
 (224 x 224, pixel rescaling)
          |
          v
   Pretrained VGG16
  (feature extraction)
          |
          v
   Dense classification head
          |
          v
   Dent / Crack prediction


Aircraft image
      |
      v
 BLIP processor
      |
      v
 Pretrained BLIP model
      |
      +------> Short caption prompt
      |
      +------> Descriptive prompt
      |
      v
 Generated text
Repository structure
aircraft-damage-classification-captioning/
├── Aircraft_Damage_Classification_and_Captioning.ipynb
├── README.md
├── requirements.txt
└── .gitignore
The dataset and pretrained model weights are downloaded when the notebook runs; they are not included in this repository.
Dataset
The notebook downloads the Aircraft Damage Dataset from the Skills Network-hosted archive:
- Dataset archive
- Roboflow dataset page
The source notebook identifies the dataset as CC BY 4.0. Check the dataset page and comply with its attribution terms if you use or redistribute the data.

The expected extracted directory structure is:
aircraft_damage_dataset_v1/
├── train/
│   ├── dent/
│   └── crack/
├── valid/
│   ├── dent/
│   └── crack/
└── test/
    ├── dent/
    └── crack/
Technologies used
- Python
- TensorFlow and Keras
- VGG16 and transfer learning
- ImageDataGenerator
- NumPy and Matplotlib
- PyTorch
- Hugging Face Transformers
- Salesforce BLIP
- Pillow
- Jupyter Notebook
Getting started
Run in Google Colab
1. Clone or download this repository.
2. Open Aircraft_Damage_Classification_and_Captioning.ipynb in Google Colab.
3. Select a runtime. A GPU runtime is recommended for faster model training and inference, if available.
4. Run the setup and dependency-installation cells.
5. Execute the notebook cells in order.
6. Review the classifier's training curves, test evaluation, sample prediction, and BLIP-generated text.
Run locally
Use Python 3.10 or 3.11 in a virtual environment.

Create a virtual environment
python -m venv .venv
Activate it

Windows PowerShell:
.venv\Scripts\Activate.ps1
macOS / Linux:
source .venv/bin/activate
Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt
Launch Jupyter
jupyter notebook
Open the notebook and run its cells in order. The requirements file provides a CPU-oriented baseline. For GPU acceleration, install TensorFlow and PyTorch builds compatible with your operating system, Python version, and CUDA configuration.
Model details
VGG16 classifier
- Backbone: VGG16 pretrained on ImageNet.
- Input size: 224 × 224 × 3.
- Feature extraction: The original VGG16 classification head is removed and the pretrained layers are frozen.
- Classification head: Flatten layer, two dense layers with 512 units and ReLU activation, dropout layers, and a final one-unit sigmoid output.
- Loss: Binary cross-entropy.
- Optimizer: Adam with a learning rate of 0.0001.
- Metric: Accuracy.
- Classes: dent and crack.
BLIP image captioning
- Model: Salesforce/blip-image-captioning-base.
- Processor: Hugging Face BlipProcessor.
- Generation: The notebook supplies an image and a task-specific prompt to BLIP.
- Outputs: A short caption or a more descriptive prompt-guided text output.
Notes and limitations
- This project is an educational prototype, not a certified aircraft-inspection system. Do not use its predictions to determine aircraft airworthiness or maintenance requirements.
- Classification performance depends on dataset quality, class balance, training configuration, and how closely new images resemble the training data.
- BLIP may overlook, misidentify, or invent details, particularly for small or technical surface defects. Generated text should be treated as an approximate visual description, not an inspection report.
- The caption and summary modes use the same pretrained BLIP model; no separate summarization model is trained.
- Training and inference time depend on available hardware. Initial runs also download the dataset and pretrained model weights.
Acknowledgements and attribution
The source notebook credits Vandana Pandey, with other contributors Srishti Srivastava and Aman Aggarwal, and includes an IBM Corporation copyright notice. Preserve applicable original attributions and notices when reusing or adapting the source material.

Dataset: Aircraft Damage Dataset linked above. The source notebook states CC BY 4.0; consult the dataset page for the applicable attribution details.
GitHub repository description
Aircraft surface-damage classification using transfer learning with VGG16, combined with image captioning and prompt-guided descriptions using the pretrained BLIP model.
