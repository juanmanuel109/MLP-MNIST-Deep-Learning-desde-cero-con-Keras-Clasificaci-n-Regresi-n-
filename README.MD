🎨 MLP-MNIST: Deep Learning from Scratch with Keras

Classification & Regression with a Multilayer Perceptron (MLP)

This project demonstrates how to build, train, and evaluate Multilayer Perceptron (MLP) models using the MNIST handwritten digits dataset.
Two approaches are implemented:
	•	🔢 Classification — Predict the digit (0–9)
	•	📈 Regression — Predict a continuous numeric value from the image

The notebook includes data preparation, visualization, model training with callbacks, performance evaluation, and prediction examples.

⸻

🚀 Features
	•	MinMax (0–1) normalization of images
	•	Flattening 28×28 images for dense networks
	•	Interactive image viewer using ipywidgets
	•	Keras Sequential API for model construction
	•	Professional training setup:
	•	EarlyStopping
	•	ModelCheckpoint
	•	Metrics: Accuracy, Loss, MAE, Classification Report
	•	Full comparison between classification vs. regression MLPs
⸻

📊 Results

🧠 Classification Model
	•	Final accuracy: ≈ 95%
	•	Strong performance across all digit classes
	•	Stable learning thanks to callback configuration

📈 Regression Model
	•	Mean Absolute Error (MAE): ≈ 0.55
	•	Learns meaningful patterns, but less precise than classification (as expected)

⸻

🧰 Technologies Used
	•	Python 3
	•	TensorFlow / Keras
	•	Scikit-learn
	•	NumPy
	•	Matplotlib
	•	ipywidgets

⸻

🧠 What You Learn
	•	How to preprocess image data for dense networks
	•	How to build and train Keras models
	•	Difference between classification and regression in deep learning
	•	How to evaluate models professionally
	•	How to visualize predictions
	•	Good practices with callbacks and validation splits

⸻

📷 Prediction Examples

Classification

Image → probability vector (10 classes) → predicted digit.

Regression

Image → continuous value output (e.g., 6.74) → can be rounded to the nearest digit.

⸻

🏁 Conclusion

This repository provides a clear and practical introduction to using MLPs for image tasks with Keras.
It is ideal for beginners, students, or anyone wanting to learn how to implement deep learning models from scratch.

⸻

✨ Author

Juan Manuel Ordoñez Fajardo
Educational project to strengthen deep learning skills 👨‍💻🔥