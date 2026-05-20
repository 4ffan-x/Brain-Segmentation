# 🧠 Brain-Segmentation

A deep learning based medical imaging project for **Brain MRI Segmentation** and **Brain Tumor Detection** using **U-Net architectures**.  
This project combines two segmentation models to analyze MRI scans, detect tumor regions, segment the brain area, and estimate tumor severity based on tumor burden percentage.

---

# 📌 Project Overview

This repository contains three major components:

1. 🧩 **Brain Tumor Segmentation**
   - Detects and segments tumor regions from MRI images.

2. 🧠 **Brain Segmentation**
   - Segments the complete brain region from MRI scans.

3. 📊 **Combined Tumor Burden Analysis**
   - Uses both segmentation outputs to calculate:
     - Tumor Area
     - Brain Area
     - Tumor Percentage
     - Tumor Severity

The models are built using **U-Net**, a powerful convolutional neural network widely used in biomedical image segmentation.

---

# 🖼️ Output Samples

## 🎯 Brain Tumor Mask Detection
Detects and highlights tumor regions from MRI scans.

![](assets/download2.png)

---

## 🧩 Brain Mask Detection
Segments the complete brain region from MRI images.

![](assets/download.png)

---

## 📊 Brain & Tumor Segmentation with Tumor Percentage
Combines both models to estimate tumor severity based on tumor burden.

![](assets/download1.png)

---

# 🚀 Features

- ✅ Brain MRI tumor segmentation
- ✅ Brain mask extraction
- ✅ Tumor burden calculation
- ✅ Tumor severity categorization
- ✅ Grad-CAM visualization for interpretability
- ✅ External MRI image prediction
- ✅ Overlay visualization of segmentation masks
- ✅ Support for Axial, Coronal, and Sagittal slices
- ✅ Memory-efficient chunked preprocessing
- ✅ TensorFlow/Keras based implementation

---

# 🧠 Model Architecture

The project uses **U-Net**, a deep convolutional encoder-decoder architecture specifically designed for image segmentation tasks.

## 🔻 Encoder (Downsampling)
- Convolutional Layers
- Batch Normalization
- ReLU Activation
- Max Pooling

## 🔺 Decoder (Upsampling)
- Conv2DTranspose / UpSampling
- Skip Connections
- Feature Concatenation

## 🎯 Output Layer
- Sigmoid Activation
- Binary Segmentation Mask

---

# 📂 Datasets Used

## 1️⃣ LGG MRI Segmentation Dataset
Used for **Brain Tumor Segmentation**

### Dataset Contents
- Brain MRI Images
- Corresponding Tumor Masks

### Task
Binary segmentation of tumor regions.

---

## 2️⃣ NFBS Dataset
Used for **Brain Segmentation**

### Dataset Contents
- T1-weighted MRI scans (.nii files)
- Brain masks
- Skull-stripped images

### Task
Binary segmentation of brain tissue.

---

# ⚙️ Data Preprocessing

## Common Preprocessing Steps

- Image resizing to **128x128**
- Pixel normalization to **[0,1]**
- Channel dimension expansion
- Mask binarization
- Train-validation-test splitting

---

## 🧩 Brain Tumor Segmentation Preprocessing

- Loaded `.tif` MRI images and masks
- Resized images to `(128,128)`
- Normalized pixel intensities
- Expanded mask dimensions
- Split dataset into:
  - 80% Training
  - 20% Testing

---

## 🧠 Brain Segmentation Preprocessing

- Loaded 3D `.nii` MRI volumes using `nibabel`
- Extracted 2D slices from:
  - Axial Plane
  - Coronal Plane
  - Sagittal Plane
- Processed slices from 10%-90% of volume
- Chunked dataset processing for memory efficiency
- Saved processed chunks as `.npy`

---

# 🏋️ Training Details

## 🎯 Tumor Segmentation Model

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Learning Rate | 1e-4 |
| Loss Function | Dice Loss |
| Metrics | Dice Coefficient, IoU |
| Epochs | 20 |
| Batch Size | 32 |

---

## 🧠 Brain Segmentation Model

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Learning Rate | 1e-4 |
| Loss Function | Binary Crossentropy |
| Metrics | Accuracy |
| Epochs | 10 |
| Batch Size | 4 |

---

# 📈 Evaluation Metrics

The models were evaluated using multiple segmentation metrics:

- ✅ Dice Coefficient
- ✅ Intersection over Union (IoU)
- ✅ Accuracy
- ✅ Confusion Matrix
- ✅ Precision
- ✅ Recall
- ✅ F1-Score
- ✅ ROC Curve
- ✅ AUC Score

---

# 🔥 Grad-CAM Interpretability

Grad-CAM (Gradient-weighted Class Activation Mapping) was implemented to improve interpretability.

### Purpose
- Visualize important regions influencing predictions
- Highlight tumor-relevant areas
- Improve trust in model predictions

### Output
- Heatmaps overlaid on MRI scans

---

# 📊 Tumor Severity Analysis

The combined segmentation pipeline calculates tumor burden relative to total brain area.

## Formula

```python
Tumor Percentage = (Tumor Area / Brain Area) * 100
```

---

## Severity Categories

| Tumor Percentage | Severity |
|---|---|
| 0% | No Tumor |
| 0 - 3% | Mild |
| 3 - 7% | Moderate |
| > 7% | Severe |

---

# 🖥️ Combined Segmentation Pipeline

The final pipeline:

1. Loads MRI image
2. Applies preprocessing
3. Generates:
   - Brain mask
   - Tumor mask
4. Calculates:
   - Tumor area
   - Brain area
   - Tumor percentage
5. Predicts severity level
6. Displays overlay visualizations

---

# 📂 Project Structure

```bash
Brain-Segmentation/
│
├── assets/
│   ├── download.png
│   ├── download1.png
│   └── download2.png
│
├── notebooks/
│   ├── brain_tumor_segmentation.ipynb
│   ├── brain_segmentation.ipynb
│   └── combined_segmentation.ipynb
│
├── models/
│   ├── unet_brain_tumor_segmentation.keras
│   └── brain_segmentation_unet.keras
│
├── README.md
└── requirements.txt
```

---

# 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Nibabel
- PIL

---


# 📊 Results

## Brain Segmentation Performance
- Validation Accuracy: **99.64%**
- High AUC-ROC score
- Strong mask localization performance

## Tumor Segmentation Performance
- Accurate tumor localization
- Strong Dice and IoU scores
- Effective Grad-CAM visualization

---

# 🔮 Future Improvements

- 🔹 Multi-class tumor segmentation
- 🔹 3D U-Net implementation
- 🔹 Batch image prediction
- 🔹 Web deployment using Streamlit/Flask
- 🔹 Improved attention-based architectures
- 🔹 Real-time MRI analysis

---

# 👨‍💻 Author

## Md Affan

Deep Learning & Medical Imaging Enthusiast

---

# ⭐ Acknowledgements

- LGG MRI Segmentation Dataset
- NFBS Dataset
- TensorFlow & Keras
- Open-source medical imaging community
