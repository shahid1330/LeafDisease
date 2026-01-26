# Leaf Disease Detection Using Deep Learning

## 📋 Table of Contents
- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Solution Approach](#solution-approach)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Model Architecture](#model-architecture)
- [Performance Metrics](#performance-metrics)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Results](#results)
- [Future Improvements](#future-improvements)

## 🌟 Overview

This project implements a **Convolutional Neural Network (CNN)** based deep learning solution for automated detection and classification of leaf diseases in various fruit plants. The system can identify whether a leaf is healthy or diseased across multiple plant species, helping in early disease detection and prevention.

## 🎯 Problem Statement

Plant diseases pose a significant threat to agricultural productivity and food security. Traditional methods of disease identification require expert knowledge and can be time-consuming. This project addresses the following challenges:

- **Manual Inspection Limitations**: Traditional visual inspection by farmers or experts is subjective and time-consuming
- **Early Detection**: Difficulty in identifying diseases at early stages when intervention is most effective
- **Scalability**: Need for automated systems that can process large volumes of plant images quickly
- **Accessibility**: Requirement for tools that can be used by farmers without specialized knowledge

The solution provides an **automated, accurate, and accessible** way to detect leaf diseases in real-time, enabling timely interventions and better crop management.

## 📊 Dataset

The dataset consists of leaf images from **5 different fruit plants**, with both healthy and diseased samples:

### Plant Categories:
1. **Guava** (Healthy & Diseased)
2. **Jamun** (Healthy & Diseased)
3. **Lemon** (Healthy & Diseased)
4. **Mango** (Healthy & Diseased)
5. **Pomegranate** (Healthy & Diseased)

### Dataset Statistics:
- **Total Classes**: 10 (5 plants × 2 conditions)
- **Image Size**: 256×256 pixels
- **Color Channels**: RGB (3 channels)
- **Data Split**:
  - Training Set: 80%
  - Validation Set: 10%
  - Test Set: 10%

### Dataset Structure:
```
images/
├── guava_diseased/
├── guava_healthy/
├── jamun_diseased/
├── jamun_healthy/
├── lemon_diseased/
├── lemon_healthy/
├── mango_diseased/
├── mango_healthy/
├── pomegranate_diseased/
└── pomegrenate_healthy/
```

## 🔬 Solution Approach

The project implements a **Convolutional Neural Network (CNN)** for multi-class image classification:

### Workflow:
1. **Data Preprocessing**
   - Images resized to 256×256 pixels
   - Data augmentation techniques applied
   - Dataset shuffling for better training
   - Batch processing with batch size of 32

2. **Model Training**
   - Custom CNN architecture with multiple convolutional layers
   - Dropout layers for regularization
   - Batch normalization for faster convergence
   - Adam optimizer with learning rate of 0.001
   - Sparse Categorical Crossentropy loss function
   - Training for 30 epochs

3. **Evaluation**
   - Comprehensive performance metrics calculation
   - Confusion matrix visualization
   - Per-class accuracy analysis
   - Model testing on unseen data

4. **Prediction**
   - Real-time leaf disease classification
   - Confidence score for each prediction
   - Visual comparison of predicted vs actual labels

## 📁 Project Structure should be like this:

```
Deba Leaf/
│
├── New_CNN.ipynb                    # Main CNN implementation notebook
├── LeafDisease.ipynb                # Alternative disease detection approach
├── README.md                        # Project documentation
│
├── images/                          # Training dataset
│   ├── guava_diseased/
│   ├── guava_healthy/
│   ├── jamun_diseased/
│   ├── jamun_healthy/
│   ├── lemon_diseased/
│   ├── lemon_healthy/
│   ├── mango_diseased/
│   ├── mango_healthy/
│   ├── pomegranate_diseased/
│   └── pomegrenate_healthy/
│
├── Dataset/                         # Test data and annotations
│   ├── test/
│   └── train/
│
├── Documents/                       # Project documentation
│   ├── Dataset_Link.txt
│   ├── Background Study/
│   ├── Confusion Matrix/
│   ├── graphs/
│   ├── Reports/
│   └── WeeklySlides/
│
└── Old Model GLCM/                 # Previous GLCM-based approach
    └── Old_GLCM.ipynb
```

## 🛠️ Technologies Used

### Core Technologies:
- **Python 3.x**: Primary programming language
- **TensorFlow 2.x**: Deep learning framework
- **Keras**: High-level neural networks API

### Libraries:
- **NumPy**: Numerical computations
- **Pandas**: Data manipulation
- **Matplotlib**: Data visualization
- **Seaborn**: Statistical visualizations
- **OpenCV (cv2)**: Image processing
- **Pillow (PIL)**: Image handling
- **Scikit-learn**: Metrics and evaluation
- **SciPy**: Scientific computing

### Development Environment:
- **Jupyter Notebook**: Interactive development
- **VS Code**: Code editing

## 🏗️ Model Architecture

The CNN model consists of multiple layers designed for feature extraction and classification:

### Key Components:
- **Convolutional Layers**: Extract spatial features from leaf images
- **MaxPooling Layers**: Reduce spatial dimensions and computation
- **Batch Normalization**: Stabilize and accelerate training
- **Dropout Layers**: Prevent overfitting
- **Dense Layers**: Perform final classification
- **Softmax Activation**: Output probability distribution over 10 classes

### Model Configuration:
- **Input Shape**: (256, 256, 3)
- **Batch Size**: 32
- **Optimizer**: Adam (learning_rate=0.001)
- **Loss Function**: Sparse Categorical Crossentropy
- **Epochs**: 30

## 📈 Performance Metrics

The model is evaluated using comprehensive metrics:

### Overall Metrics:
- **Accuracy**: Overall classification accuracy
- **Loss**: Training and validation loss curves

### Per-Class Metrics:
- **Accuracy**: Individual class accuracy
- **Precision**: True positive / (True positive + False positive)
- **Recall (Sensitivity)**: True positive / (True positive + False negative)
- **Specificity**: True negative / (True negative + False positive)
- **F1-Score**: Harmonic mean of precision and recall

### Visualization:
- **Confusion Matrix**: Visual representation of classification performance
- **Training Curves**: Accuracy and loss over epochs
- **Prediction Examples**: Side-by-side comparison of actual vs predicted

## 🚀 Getting Started

### Prerequisites:
```bash
Python 3.7+
pip (Python package manager)
```

### Installation:

1. **Clone or download this repository**

2. **Install required packages**:
```bash
pip install tensorflow
pip install numpy pandas matplotlib seaborn
pip install opencv-python pillow
pip install scikit-learn scipy
pip install jupyter
```

### Dataset Setup:
- Ensure the `images/` folder contains all plant leaf images organized by category
- Verify the folder structure matches the expected format

## 💻 Usage

### Running the Notebook:

1. **Launch Jupyter Notebook**:
```bash
jupyter notebook
```

2. **Open the main notebook**:
   - Navigate to `New_CNN.ipynb`

3. **Execute cells sequentially**:
   - Run all cells in order to:
     - Import libraries
     - Load and preprocess dataset
     - Build the CNN model
     - Train the model
     - Evaluate performance
     - Make predictions

### Training the Model:
```python
# The model trains automatically when running the notebook
# Training parameters can be adjusted:
BATCH_SIZE = 32    # Adjust based on available memory
IMAGE_SIZE = 256   # Image dimensions
EPOCHS = 30        # Number of training epochs
```

### Making Predictions:
The notebook includes prediction functions that:
- Take a leaf image as input
- Process and normalize the image
- Output the predicted class
- Display confidence percentage

## 🎯 Results

The model provides:

1. **High Accuracy Classification**: Distinguishes between 10 different classes (5 plants × 2 conditions)

2. **Detailed Performance Analysis**:
   - Per-class accuracy metrics
   - Confusion matrix showing classification patterns
   - Sensitivity, specificity, precision, and F1-scores for each class

3. **Visual Predictions**:
   - Sample predictions with confidence scores
   - Side-by-side comparison of actual vs predicted labels
   - Training/validation accuracy and loss curves

4. **Comprehensive Evaluation**:
   - Separate evaluation on training, validation, and test sets
   - Identification of well-performing and challenging classes

## 🔮 Future Improvements

Potential enhancements for the project:

1. **Model Optimization**:
   - Implement transfer learning with pre-trained models (ResNet, VGG, EfficientNet)
   - Hyperparameter tuning for better performance
   - Ensemble methods combining multiple models

2. **Data Augmentation**:
   - Additional augmentation techniques (rotation, zoom, brightness adjustment)
   - Expand dataset with more plant species and disease types
   - Handle class imbalance if present

3. **Deployment**:
   - Create a web application for easy access
   - Develop mobile app for field usage
   - Implement real-time detection from camera feed

4. **Features**:
   - Multi-disease detection per leaf
   - Severity assessment of diseases
   - Treatment recommendations based on predictions
   - Integration with agricultural advisory systems

5. **Performance**:
   - Model compression for edge deployment
   - Faster inference time
   - Support for batch processing of multiple images

---

## 👥 Contributors

This project was developed as part of a research initiative in agricultural technology and plant disease detection.

## 📞 Contact

For questions, suggestions, or collaborations regarding this project, please reach out through the repository.

---

**Note**: This project is designed for educational and research purposes in the field of agricultural technology and computer vision. The model should be validated with domain experts before deployment in production environments.
