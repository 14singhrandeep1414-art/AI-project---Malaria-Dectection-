# AI-project---Malaria-Dectection-
A deep learning system that classifies segmented red blood cell images as **Parasitized** or **Uninfected**, using a custom Convolutional Neural Network (CNN) with Grad-CAM visual explanations.

> **Disclaimer:** This is an educational prototype. It is not a medical device and must not replace laboratory testing or clinical judgment.

## Overview

Malaria is usually diagnosed by microscopic examination of Giemsa-stained blood films. This process is slow and depends heavily on the skill of the microscopist. PLASMO explores how computer vision can support screening by classifying individual cell images and showing which regions influenced each prediction.

## Key Features

- Binary classification of single red blood cell images
- Grad-CAM heatmaps for model interpretability
- FastAPI backend with a `POST /predict` endpoint
- HTML web interface for image-based diagnosis
- TensorFlow Lite conversion and quantization for edge devices

## Dataset

[Cell Images for Detecting Malaria](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria) contains 27,558 images, split equally between the two classes (13,779 each). It is downloaded using `kagglehub`.

## Methodology

**Preprocessing**

- Images resized to 64 × 64 RGB and pixel values scaled to [0, 1]
- Stratified split: 70% training, 15% validation, 15% testing (seed 42)
- Augmentation on training data only: rotation (20°), zoom (0.2), horizontal flip

**Model architecture**

```
Input (64×64×3)
 → [Conv2D(32)  → BatchNorm → MaxPool]
 → [Conv2D(64)  → BatchNorm → MaxPool]
 → [Conv2D(128) → BatchNorm → MaxPool]
 → Flatten → Dense(128, ReLU) → Dropout(0.5)
 → Dense(1, Sigmoid)
```

**Training:** Adam optimizer (learning rate 0.001), binary cross-entropy loss, batch size 32, up to 15 epochs, with `EarlyStopping`, `ReduceLROnPlateau` and `ModelCheckpoint`.

## Results

Evaluated on 4,134 held-out test images:

| Class | Precision | Recall | F1-score |
|---|---|---|---|
| Parasitized | 0.97 | 0.95 | 0.96 |
| Uninfected | 0.95 | 0.97 | 0.96 |

**Overall accuracy: approximately 96%**

| Model format | Size |
|---|---|
| Keras (`.keras`) | 2729.83 KB |
| TFLite float32 | 2674.78 KB |
| TFLite quantized | 680.46 KB (about 75% smaller than Keras) |

## Tech Stack

Python, TensorFlow/Keras, TensorFlow Lite, scikit-learn, NumPy, Pandas, OpenCV, Pillow, FastAPI, HTML

## Getting Started

```bash
git clone <your-repository-url>
cd AI-project---Malaria-Dectection-
pip install tensorflow scikit-learn numpy pandas opencv-python pillow kagglehub fastapi uvicorn python-multipart
```

1. Run `Malaria_Detection.ipynb` to train the model and create `malaria_model.keras`.
2. Start the backend with `uvicorn app:app --reload`.
3. Open the HTML interface in your browser and upload a cell image.

## Limitations

- Works only on pre-cropped single-cell images, not full blood smear slides
- Does not identify the *Plasmodium* species, life-cycle stage or parasite density
- Trained on a single dataset, so accuracy may drop on slides from other laboratories

## Future Scope

- Cell detection on whole slides using YOLO or Mask R-CNN
- Comparison with transfer-learning models such as ResNet50 and MobileNetV3
- Patient-level data splitting to reduce data leakage
- A mobile app using the quantized model
