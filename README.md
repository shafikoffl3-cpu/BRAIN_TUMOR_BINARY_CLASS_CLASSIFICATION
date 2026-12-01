# 🧠 Brain Tumor Detection Using Deep Learning

## 📌 Project Overview
This project focuses on detecting brain tumors from MRI (Magnetic Resonance Imaging) images using Deep Learning techniques. A Convolutional Neural Network (CNN) is developed using TensorFlow and Keras to classify MRI images into two categories: **Tumor Detected** and **No Tumor Detected**.

## 🎯 Project Objective
To develop a deep learning model that analyzes brain MRI images and performs automated image classification for preliminary brain tumor screening.

## 🛠️ Technologies Used
- Python
- Google Colab
- TensorFlow
- Keras
- CNN (Convolutional Neural Network)
- NumPy
- Matplotlib

## 📂 Dataset Details
- Dataset: Brain MRI Image Dataset
- Training Images: 6,999
- Validation Images: 1,748
- Image Size: 224 × 224 × 3
- Classification: Binary Classification

## ⚙️ Model Architecture
The CNN model consists of:
1. Convolutional Layer (32 Filters)
2. Max Pooling Layer
3. Convolutional Layer (64 Filters)
4. Max Pooling Layer
5. Convolutional Layer (128 Filters)
6. Max Pooling Layer
7. Flatten Layer
8. Dense Layer (128 Neurons)
9. Output Layer (Sigmoid Activation)

## 📊 Model Performance
- Training Epochs: 5
- Training Accuracy: 99.47%
- Validation Accuracy: 99.66%
- Optimizer: Adam
- Loss Function: Binary Crossentropy

*Accuracy values are from the recorded training run and do not establish clinical performance.*

## 🔍 Project Workflow
1. Import the required libraries.
2. Load the brain MRI dataset.
3. Preprocess and resize MRI images.
4. Split the dataset into training and validation sets.
5. Build the CNN architecture.
6. Train and validate the model.
7. Save the trained model.
8. Load the model for testing.
9. Predict tumor presence from MRI images.

## 🚀 How to Run
1. Open Google Colab.
2. Upload the project notebook.
3. Connect your Google Drive.
4. Place the brain MRI dataset in the specified directory.
5. Run all notebook cells.
6. Upload or select an MRI image for prediction.

## 📌 Future Improvements
- Improve model generalization using independent datasets.
- Explore advanced CNN architectures.
- Develop a user-friendly web application.
- Add explainable AI techniques for visualizing model predictions.

## ⚠️ Disclaimer
This project is developed for educational and research purposes only. It is not intended to replace professional medical diagnosis or treatment.

## 👨‍💻 Author
**MOHAMMED SHAFIK A**

B.Tech – Artificial Intelligence and Data Science

Sethu Institute of Technology
