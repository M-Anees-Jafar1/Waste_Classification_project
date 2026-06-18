# Waste Segregation Classifier using CNN (PyTorch)

This is a Deep Learning project designed to automatically classify waste materials from images to make recycling processes faster and more efficient. The project is built using PyTorch and a Convolutional Neural Network (CNN) architecture.

## 🌟 Features
- **Real-world Application:** Automating waste sorting for eco-friendly recycling systems.
- **Framework:** Developed using PyTorch and trained on Google Colab utilizing a Free T4 GPU backend.
- **Modular Workflow:** Divided into separate training and inference notebooks for clean, professional code management.

## 📊 Dataset Details
The model was trained on a public waste classification dataset from Kaggle.
🔗 **Dataset Link:** [Kaggle Waste Classification Dataset](https://www.kaggle.com/datasets/techsavyy/waste-classification-data)

The dataset consists of 6 distinct target classes:
- Paper (Papier)
- Cardboard (Carton)
- Plastic (Plastique)
- Metal
- Glass (Verre)
- General Waste (Dechets)

*Note: The original dataset folder names were in French. They have been dynamically mapped to English labels during inference using a Python dictionary.*

## 📂 Repository Structure
This repository contains two main Jupyter Notebooks:
1. `Waste_Classifier_Training.ipynb` — Handles data loading, image normalization, CNN model initialization, and the training loop over 40 epochs.
2. `Waste_Classifier_Inference.ipynb` — A lightweight pipeline that loads the saved model weights from Google Drive and runs predictions on custom uploaded images.

## 🧠 Model Architecture (CNN)
The CNN structure is kept simple yet effective:
- **Feature Extraction:** 3 Convolutional Layers (`Conv2d`) with `ReLU` activations followed by Max Pooling (`MaxPool2d`) layers.
- **Classification Head:** Fully Connected Layers (`nn.Linear`) mapped down to `256` hidden units to match the saved checkpoint weights smoothly.

## 📈 Results & Core Learning (Overfitting)
- **Training Accuracy:** ~90.64% (Final Train Loss: 0.2704)
- **Test Accuracy:** ~28.03%

### 💡 Project Insight
A key takeaway from this project was experiencing a classic case of **Overfitting**. The model performed exceptionally well on the training data (90%+ accuracy) because it had thousands of examples to learn from. However, the test accuracy remained lower because the testing folder contained a heavily limited number of images (less than 10% of the distribution). 

In real-world production settings, this **Data Imbalance** can be resolved by applying Data Augmentation strategies (rotations, scaling, flips) or restructuring the train-test split evenly.

## 🚀 How to Run

1. **To Train the Model:** Open `Waste_Classifier_Training.ipynb` to view the step-by-step training process and export the weights.
2. **To Run Predictions:** - Open `Waste_Classifier_Inference.ipynb`.
   - Load the trained weight checkpoint file (`waste_classifier_model.pth`).
   - Upload any custom image of trash and execute `predict_waste("your_image.jpg")` to see the model classify it in real-time!
