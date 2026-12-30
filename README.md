# Fashion-MNIST Image Classification Using CNN

## 1. Project Overview

This project focuses on developing a **Convolutional Neural Network (CNN)** using TensorFlow and Keras to classify fashion images from the Fashion-MNIST dataset into 10 different categories.

It demonstrates the complete deep learning workflow, including data preprocessing, model development, training, evaluation, visualization, and deployment through an interactive Gradio web application.

The application allows users to test the trained model by either uploading an image or capturing one directly using a webcam.

## 2. Project Objectives

- Develop and train a CNN model for fashion image classification.
- Apply image preprocessing techniques.
- Evaluate model performance using test accuracy and a confusion matrix.
- Visualize training and validation performance.
- Deploy the trained model through an interactive Gradio interface.
- Support image classification through both file upload and webcam capture.

## 3. Dataset Description

The project uses the **Fashion-MNIST dataset**, which consists of 70,000 grayscale images of fashion items.

| Parameter | Description |
|---|---|
| Total images | 70,000 |
| Training images | 60,000 |
| Testing images | 10,000 |
| Image dimensions | 28 × 28 pixels |
| Number of classes | 10 |
| Image format | Grayscale |

The ten categories are:

1. T-shirt/top
2. Trouser
3. Pullover
4. Dress
5. Coat
6. Sandal
7. Shirt
8. Sneaker
9. Bag
10. Ankle boot

## 4. Model Architecture and Training

A Convolutional Neural Network (CNN) was developed using TensorFlow and Keras to learn visual patterns and classify fashion images.

### Training Configuration

| Parameter | Value |
|---|---|
| Model | Convolutional Neural Network (CNN) |
| Framework | TensorFlow / Keras |
| Epochs | 5 |
| Batch Size | 64 |
| Validation Split | 20% |
| Optimizer | Adam |
| Loss Function | Sparse Categorical Crossentropy |

### CNN Architecture

The following diagram illustrates the CNN architecture used in this project.

![CNN Architecture](diagrams/CNN_Architecture.png)

## 5. Model Performance and Evaluation

The trained CNN achieved **89.05% test accuracy** on the Fashion-MNIST test dataset.

The model was evaluated using:
- Test accuracy.
- Training and validation accuracy.
- Training and validation loss.
- Confusion matrix.
- Sample image predictions.

### 5.1 Training and Validation Accuracy

![Training and Validation Accuracy](outputs/Training_Validation_Accuracy.png)

### 5.2 Training and Validation Loss

![Training and Validation Loss](outputs/Training_Validation_Loss.png)

### 5.3 Confusion Matrix

![Confusion Matrix](outputs/Confusion_Matrix.png)

### 5.4 Sample Images

![Sample Images](outputs/Sample_Images.png)

### 5.5 Prediction Results

![CNN Prediction Results](outputs/CNN_Prediction_Results.png)

## 6. Interactive Web Application

The project includes a Gradio-based web application that allows users to interact with the trained CNN model.

### Main Features

- **Image Upload:** Upload a clothing image from a local device for classification.
- **Webcam Capture:** Capture an image directly using a webcam.
- **Image Preprocessing:** Convert images to grayscale and resize them to the required 28 × 28 input dimensions.
- **Prediction:** Display the predicted fashion category.
- **Prediction Comparison:** Compare predictions from different image-framing approaches and indicate uncertainty when they disagree.
- **Training Results:** View the model architecture, sample images, training curves, and confusion matrix.

## 7. Project Structure

The repository is organized as follows:

```text
FashionMNIST-CNN-Classificatio/
│
├── diagrams/
│   └── CNN_Architecture.png
│
├── models/
│   └── fashion_mnist_cnn.keras
│
├── outputs/
│   ├── CNN_Prediction_Results.png
│   ├── Confusion_Matrix.png
│   ├── Sample_Images.png
│   ├── Training_Validation_Accuracy.png
│   └── Training_Validation_Loss.png
│
├── CNN_Fashion_MNIST_Image_Classification.executed.ipynb
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 8. Installation and Setup

Follow these steps to set up the project locally.

## 8. Installation and Setup

Follow these steps to set up the project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/akiclementine2020-droid/FashionMNIST-CNN-Classificatio.git
```

### Step 2: Navigate to the Project Directory

```bash
cd FashionMNIST-CNN-Classificatio
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```


## 9. Running the Application

To launch the Gradio web application, run:

```bash
python app.py
```

After launching, open the local Gradio URL displayed in the terminal to access the application.

Users can upload a clothing image or capture one using a webcam to obtain a predicted fashion category.

## 10. Technologies Used

- Python
- TensorFlow
- Keras
- Convolutional Neural Networks (CNN)
- NumPy
- Matplotlib
- Scikit-learn
- Gradio
- Pillow
- Jupyter Notebook

## 11. Limitations

The model was trained and evaluated on the Fashion-MNIST dataset, which contains standardized grayscale images. Its performance on ordinary real-world photographs may differ due to variations in backgrounds, lighting, image quality, and object positioning.

Therefore, predictions on real-world images should be interpreted with caution.

## 12. Author

**AKINGENEYE Clementine**

- GitHub: [@akiclementine2020-droid](https://github.com/akiclementine2020-droid)
- Project: Fashion-MNIST Image Classification Using Convolutional Neural Networks






