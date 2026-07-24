# 👁️ Retinal Disease Detection from OCT Images Using Deep Learning

## 🧠 Custom Multi-Scale Feature Extraction Algorithm for Retinal OCT Image Classification

A custom deep learning feature extraction algorithm developed for retinal disease classification from Optical Coherence Tomography (OCT) images. The algorithm combines **multi-scale convolutional feature extraction** with **transfer learning using VGG16** to improve feature representation before classification.

---

# 📖 Overview

This repository contains the implementation of a **Custom Multi-Scale Feature Extraction Module** developed as part of our **B.Tech Final Year Project** on retinal disease detection.

Unlike a standard VGG16 model, this approach first extracts image features using two parallel convolutional branches with different kernel sizes (3×3 and 5×5). The extracted features are fused and then passed to a pretrained VGG16 model for deep feature extraction and final classification.

The model classifies retinal OCT images into four categories:

- 🔴 CNV (Choroidal Neovascularization)
- 🟠 DME (Diabetic Macular Edema)
- 🟡 DRUSEN
- 🟢 NORMAL

---

# 🏗️ Proposed Architecture

```text
                    Input OCT Image
                   (224 × 224 × 3)
                           │
                           ▼
         ┌─────────────────────────────────┐
         │     Custom Feature Extraction   │
         └─────────────────────────────────┘
                           │
          ┌────────────────┴────────────────┐
          │                                 │
          ▼                                 ▼
   3×3 Convolution                   5×5 Convolution
    (32 Filters)                      (32 Filters)
          │                                 │
   Batch Normalization             Batch Normalization
          │                                 │
          └────────────────┬────────────────┘
                           ▼
                Feature Concatenation
                 (64 Feature Channels)
                           │
                           ▼
                  Max Pooling (2×2)
                           │
                           ▼
               1×1 Convolution (64→3)
                           │
                           ▼
               Resize to 224 × 224 × 3
                           │
                           ▼
         Pretrained VGG16 (ImageNet Weights)
                           │
                           ▼
                        Flatten
                           │
                           ▼
                    Dropout (0.2)
                           │
                           ▼
                  Dense (4) + Softmax
                           │
               ┌────────┬────────┬────────┐
               ▼        ▼        ▼        ▼
              CNV      DME    DRUSEN    NORMAL
```

# ✨ Key Features

- 🔹 Custom Multi-Scale Feature Extraction
- 🔹 Parallel 3×3 and 5×5 Convolution Branches
- 🔹 Batch Normalization
- 🔹 Feature Fusion using Concatenation
- 🔹 Max Pooling
- 🔹 1×1 Convolution for Channel Reduction
- 🔹 Transfer Learning using VGG16
- 🔹 Four-Class OCT Image Classification
- 🔹 TensorFlow / Keras Implementation

---

# ⚙️ How the Algorithm Works

### Step 1
📷 Input retinal OCT images are resized to **224×224**.

### Step 2
The image is simultaneously passed through two convolution branches:

- 3×3 Convolution
- 5×5 Convolution

This allows the model to capture features at multiple spatial scales.

### Step 3
🧮 Batch Normalization is applied to both branches.

### Step 4
🔗 The extracted feature maps are concatenated.

### Step 5
📉 Max Pooling reduces the spatial dimensions while preserving important information.

### Step 6
🎯 A 1×1 convolution projects the merged 64-channel feature representation into 3 channels.

### Step 7
📐 The output is resized to **224×224**.

### Step 8
🧠 The processed feature representation is passed through a pretrained **VGG16** model.

### Step 9
The VGG16 output is flattened and passed through:

- Dropout
- Softmax Classification Layer

to predict one of the four retinal disease classes.

---

# 🚀 Transfer Learning

The model uses **Transfer Learning** with **VGG16 pretrained on ImageNet**.

Instead of training an entire deep convolutional network from scratch, pretrained VGG16 weights are reused for deep feature extraction.

Initially,

- ✅ VGG16 convolution layers are frozen.
- ✅ The custom feature extraction module learns OCT-specific features.
- ✅ Later, selected VGG16 layers can be fine-tuned for improved performance.

---

# 🛠️ Technologies Used

- 🐍 Python
- 🤖 TensorFlow
- 🧠 Keras
- ☁️ Google Colab
- 🔢 NumPy
- 📸 OpenCV
- 📊 Matplotlib

---

# 📂 Dataset

The algorithm is designed for retinal OCT image classification.

Classes:

- CNV
- DME
- DRUSEN
- NORMAL

Dataset Used:

🔗 **[Kermany 2018 OCT Dataset](https://www.kaggle.com/datasets/paultimothymooney/kermany2018)**

---

# 🔄 Project Workflow
Load Dataset
│
▼
Image Preprocessing
│
▼
Data Augmentation
│
▼
Custom Multi-Scale Feature Extraction
│
▼
Transfer Learning using VGG16
│
▼
Feature Classification
│
▼
Model Evaluation

---

# 📈 Results

| Model | Test Accuracy |
|--------|--------------:|
| Baseline VGG16 | 85.12% |
| Fine-tuned VGG16 | 85.23% |
| Proposed Custom Feature Extraction + VGG16 | 90.19% |
| ⭐ Final Fine-tuned Model | **90.70%** |

🏆 The proposed multi-scale feature extraction module improved the classification performance compared to the baseline VGG16 model by extracting richer local and global retinal features before transfer learning.

---

# 🔮 Future Improvements

- 🚀 Evaluate with other pretrained CNN architectures (ResNet, DenseNet, EfficientNet)
- 🩺 Add Explainable AI (Grad-CAM)
- ⚡ Hyperparameter Optimization
- 🌐 Model Deployment as a Web Application
- 🏥 Real-time Clinical Decision Support

---

# 👨‍💻 Authors

- **Ayan Maity**
- **Ankita Sikdar**
- **Prottay Basu**

🎓 **B.Tech (Information Technology)**  
🏫 **Final Year Project**

---

# 📜 License

This project is intended for **educational and research purposes**.
