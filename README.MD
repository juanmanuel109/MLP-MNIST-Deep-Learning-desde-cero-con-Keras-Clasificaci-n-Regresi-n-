# 🎨 MLP-MNIST
> Deep Learning from Scratch with Keras

Hi! This project is part of my learning journey in deep learning, where I explore how Multilayer Perceptrons (MLPs) can solve both **classification** and **regression** tasks using the classic MNIST handwritten digits dataset.

Please read this `README` before diving into the notebook — it will give you a clear idea of what the project includes and what you can expect to learn.

---

## 🧩 The Problem

The goal is to understand how a simple fully connected neural network (MLP) can extract meaningful patterns from images, even without using convolutional layers.

Two tasks are implemented:

### 🔢 Classification  
Predict the digit (0–9) shown in the image.

### 📈 Regression  
Predict a continuous numeric value derived from the image (a more challenging and less traditional use of MNIST).

This allows you to compare how the same architecture behaves under two different learning objectives.

---

## 📁 About the Data

The project uses the **MNIST dataset**, which contains:

- 70,000 grayscale images  
- Resolution: 28×28 pixels  
- Digits: 0 through 9  
- Format: images + labels

The data is loaded directly using `tensorflow.keras.datasets.mnist`.

Both tasks share the same preprocessing:

- **MinMax normalization (0–1)**
- **Flattening** images into 784 features
- **Optional interactive image viewer** powered by `ipywidgets`

---

## ⚙️ Technical Aspects

You will see end-to-end model development:

### 🛠️ Model Building
- Implemented using **Keras Sequential API**
- Dense + ReLU layers
- Softmax (classification) / Linear (regression)

### 📚 Training Setup
- `EarlyStopping` for optimal generalization  
- `ModelCheckpoint` to save best weights  
- Metrics:
  - Accuracy & Loss
  - MAE (for regression)
  - Classification Report

### 📊 Visualizations
- Training curves
- Sample predictions
- Error analysis

---

## 💡 Technologies Used

| Category | Technology |
|----------|------------|
| **Language** | Python 3 |
| **Deep Learning** | TensorFlow / Keras |
| **ML Utilities** | Scikit-learn |
| **Math & Data** | NumPy |
| **Visualization** | Matplotlib |
| **Interactivity** | ipywidgets |

---

## 📈 Results Summary

### 🧠 Classification MLP
- ~95% accuracy
- Clean learning curves thanks to callbacks
- Solid performance across classes

### 📉 Regression MLP
- MAE ≈ 0.55  
- Captures digit-related patterns, though less precise (expected for regression)

---

## 🚀 What You Learn

- How to prepare image data for dense neural networks  
- How to build and train Keras models  
- Differences between regression vs. classification  
- How to evaluate and visualize deep learning models  
- Good practices for callbacks, validation, and monitoring  
- How MLPs behave on vision tasks

---

## 📷 Prediction Examples

**Classification:**  
Image → 10-dim probability vector → predicted digit.

**Regression:**  
Image → continuous output (example: 6.74) → can be rounded to nearest integer.

---

## 🏁 Conclusion

This repository is a friendly and practical introduction to deep learning with MLPs.  
Perfect for students, beginners, or anyone experimenting with TensorFlow for the first time.

---

## ✨ Author

**Juan Manuel Ordoñez Fajardo**  
Educational project to strengthen deep learning skills 👨‍💻🔥