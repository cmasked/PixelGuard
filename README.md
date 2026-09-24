<div align="center">
  <h1>🔍 PixelGuard AI</h1>
  <p><strong>Deep Learning Image Forensics & Manipulation Detection</strong></p>

  [![Python 3.12](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
  [![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-red.svg)](https://pytorch.org/)
  [![Flask](https://img.shields.io/badge/Flask-Web%20App-lightgrey.svg)](https://flask.palletsprojects.com/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
</div>

<br>

PixelGuard AI is an advanced forensic web application designed to detect whether an image is **Authentic** or digitally **Tampered**. It goes beyond traditional metadata analysis by using deep learning to analyze microscopic compression artifacts and visually explain its predictions.

## ✨ Key Features

- 🖼️ **Error Level Analysis (ELA)**: Exposes invisible JPEG compression artifacts often left behind by splicing or copy-pasting.
- 🧠 **Modified ResNet50**: A custom 6-channel deep learning model that processes both standard RGB and ELA tensors simultaneously.
- 🔍 **Grad-CAM Explainability**: Generates real-time heatmaps that explicitly localize and highlight tampered regions.
- 📊 **Forensics Report**: Provides comprehensive PDF reports detailing artifact scores, EXIF metadata, and confidence metrics.
- 🚀 **Full-Stack Web UI**: Intuitive Flask-based web interface for instant drag-and-drop analysis.

---

## 🏗️ Architecture & How It Works

```text
Input Image
    │
    ├── ELA Preprocessing  →  Exposes JPEG compression artifacts
    │
    ├── ResNet50 (6-ch)    →  Learns spatial + artifact features
    │
    ├── Binary Classifier  →  Authentic / Tampered
    │
    └── Grad-CAM           →  Visual Heatmap of suspicious regions
```

Instead of standard 3-channel (RGB) input, our ResNet architecture's first convolutional layer is modified to accept **6 channels**. We concatenate the raw RGB image with the ELA-processed image, allowing the network to simultaneously learn semantic content and microscopic artifact patterns.

---

## 🚀 Quick Start (Local Setup)

### 1. Install Dependencies
It is highly recommended to use a virtual environment (Python 3.10+):
```bash
python -m venv .venv
# Activate:
# Windows: .\.venv\Scripts\Activate.ps1
# Linux/Mac: source .venv/bin/activate

# Install build tools and dependencies
pip install setuptools wheel
pip install -r requirements.txt
```

### 2. Pre-Trained Model
*Note: Due to GitHub file size limits, the trained `.pt` weights are ignored in the repository.*
Place your trained checkpoint at: `runs/real_vs_ai/best_model.pt`.

### 3. Run the Web App
```bash
python app.py
```
Open `http://localhost:5000` in your web browser.

---

## 🐳 Docker Setup

Don't want to deal with Python environments? Run PixelGuard AI via Docker:

```bash
# Build the Docker image
docker build -t pixelguard-ai .

# Run the container (maps internal port 5000 to external port 5000)
docker run -p 5000:5000 pixelguard-ai
```

---

## 🧠 Training Your Own Model

PixelGuard provides two specialized training pipelines for different forensic tasks: detecting AI-generated images vs. detecting manual photo manipulation (photoshopping).

### Pipeline A: AI-Generated vs. Real Images
Use this pipeline to train the model to distinguish between authentic photographs and AI-generated images (e.g., Midjourney, DALL-E, Stable Diffusion). 
This script expects your dataset to be simply organized into `REAL/` and `FAKE/` folders:
```bash
python train_real_vs_ai.py \
  --data-dir path/to/your/dataset \
  --out-dir runs/real_vs_ai \
  --base-model resnet50 \
  --epochs 10 \
  --batch-size 16
```

### Pipeline B: Manually Edited/Spliced vs. Real Images (CASIA 2.0)
Use this pipeline to train the model to detect manual digital manipulation, such as copy-pasting, cloning, and splicing (where ELA thrives). 
This script is specifically designed for the academic CASIA 2.0 dataset (requires `Au/`, `Tp/` and list text files):
```bash
python train_casia2.py \
  --mode train \
  --dataset_root CASIA2.0_revised \
  --out_dir runs/casia2
```

---

## 🔧 Technical Bug Fixes in Latest Version

* **Heatmap Channel Correction**: Fixed OpenCV BGR-to-RGB conversion to accurately display Grad-CAM heatmaps (hot tampered areas now correctly render as red).
* **Deep Learning Initialization**: Updated the 6-channel ResNet `conv1` initialization to divide inherited ImageNet weights by `2.0`, maintaining correct activation variance and preventing pre-trained weight shock.
* **Modern Python Compatibility**: Upgraded `requirements.txt` to remove overly strict version pinning, ensuring seamless installation on Python 3.12+ (resolving `pkgutil` deprecation errors).
* **Port Standardization**: Standardized Dockerfile and Flask application to consistently bind to port `5000`.

---

## 📄 License
This project is licensed under the MIT License. Feel free to use, modify, and distribute.