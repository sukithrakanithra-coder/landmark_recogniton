# Landmark Recognition Using CNN

## Project Overview

Landmark Recognition Using CNN is a deep learning project that identifies and classifies landmark images using a Convolutional Neural Network (CNN).

The project uses the **Google Landmark Recognition 2021 dataset** from Kaggle. It implements image preprocessing, data augmentation, CNN model training, performance evaluation and landmark prediction using Python and TensorFlow/Keras.

The model learns visual features from landmark images and predicts the corresponding landmark category for unseen images.

## Objectives

- Develop a CNN-based image classification system for landmark recognition.
- Preprocess and resize landmark images.
- Apply data augmentation to improve model generalization.
- Train a deep learning model using TensorFlow and Keras.
- Evaluate model performance using classification metrics.
- Predict landmark categories for unseen test images.

## Dataset

**Dataset:** Google Landmark Recognition 2021  
**Platform:** Kaggle

The dataset contains:

| Dataset Component | Number of Records |
|---|---:|
| Training records | 1,580,470 |
| Testing records | 10,345 |

### Dataset Files

- `train.csv` – Contains training image IDs and corresponding landmark IDs.
- `sample_submission.csv` – Provides the required submission format.
- `train/` – Contains training images.
- `test/` – Contains testing images.

**Dataset Structure**

```text
landmark-recognition-2021/
│
├── train.csv
├── sample_submission.csv
│
├── train/
│   ├── 0/
│   ├── 1/
│   └── ...
│
└── test/
    ├── 0/
    ├── 1/
    └── ...
```

### Dataset Selection

For this experimental implementation, the model uses:
- Top 10 most frequent landmark classes.
- Maximum of 100 images per class.
- 160 × 160 image dimensions.

This creates a smaller dataset for initial model development and experimentation rather than training on the entire competition dataset.

## Technologies and Libraries Used

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Pickle
- Kaggle Notebooks

## CNN Architecture

The project uses a custom Convolutional Neural Network containing five convolutional blocks.

### Convolutional Layers

| Layer | Number of Filters |
|---|---:|
| Convolutional Block 1 | 32 |
| Convolutional Block 2 | 64 |
| Convolutional Block 3 | 128 |
| Convolutional Block 4 | 256 |
| Convolutional Block 5 | 512 |

### Additional Layers

- Batch Normalization
- Max Pooling
- Flatten Layer
- Dense Layer (512 neurons)
- Dropout Regularization
- Softmax Output Layer

### Model Configuration

| Parameter | Value |
|---|---|
| Image Size | 160 × 160 |
| Batch Size | 32 |
| Maximum Epochs | 50 |
| Optimizer | SGD |
| Learning Rate | 0.001 |
| Momentum | 0.9 |
| Loss Function | Sparse Categorical Crossentropy |
| Hidden Activation | ReLU |
| Output Activation | Softmax |
| Dropout Rate | 0.5 |
| Random Seed | 42 |

## Methodology

### 1. Data Loading
The training CSV and landmark images are loaded directly from the Kaggle competition dataset.

### 2. Image Preprocessing
- Read images using OpenCV.
- Convert images from BGR to RGB.
- Resize images to 160 × 160 pixels.
- Normalize pixel values between 0 and 1.

### 3. Class Selection
Select the 10 most frequent landmark classes and limit the dataset to a maximum of 100 images per class.

### 4. Dataset Splitting
The selected dataset is divided into:
- 70% Training Data
- 15% Validation Data
- 15% Testing Data

Stratified splitting is used to maintain class distribution.

### 5. Data Augmentation
The following augmentation techniques are applied:
- Random Zoom
- Random Contrast
- Random Translation
- Random Rotation

### 6. Oversampling and Class Weighting
Oversampling is applied to balance the training classes. Class weights are also calculated to account for class distribution.

### 7. CNN Model Training
The CNN model is trained using TensorFlow/Keras with:
- SGD optimizer
- Sparse categorical crossentropy
- Early Stopping
- Reduce Learning Rate on Plateau
- Model Checkpoint

### 8. Model Evaluation
The trained model is evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 9. Landmark Prediction
The trained model predicts landmark categories for unseen test images and generates a CSV submission file.

## Model Performance and Results

The CNN model achieved the following evaluation results on the held-out test set.

| Evaluation Metric | Score |
|---|---:|
| Test Accuracy | 64% |
| Weighted Precision | 0.66 |
| Weighted Recall | 0.64 |
| Weighted F1-score | 0.63 |
| Macro F1-score | 0.63 |

**Evaluation Details:**
- Number of selected landmark classes: 10
- Number of test images used for evaluation: 150
- Accuracy: 64%

The results demonstrate the model's ability to identify landmark categories using learned image features.

## Visualizations

The project generates the following visual outputs:

- Training and Validation Loss Graph
- Training and Validation Accuracy Graph
- Confusion Matrix
- Actual Landmark Images
- Predicted Landmark Images

These visualizations help understand model performance and classification behaviour.

## Output Files

The project saves the following outputs in the Kaggle working directory:

| File | Description |
|---|---|
| `landmark_recognition_model.keras` | Trained CNN model |
| `landmark_class_names.pkl` | Saved landmark class labels |
| `best-weights.weights.h5` | Best model weights |
| `submission.csv` | Predicted landmark IDs for test images |

## How to Run the Project

1. Open Kaggle Notebooks.
2. Create a new notebook.
3. Attach the Google Landmark Recognition 2021 competition dataset.
4. Upload or copy the project Python code into the notebook.
5. Enable GPU acceleration if available.
6. Run the notebook cells.
7. Wait for image preprocessing and model training to complete.
8. View the evaluation metrics and generated graphs.
9. Access the output files from `/kaggle/working/`.

**Note:** The project uses the dataset directly from Kaggle Input and does not require downloading it again through the code.

## Project Structure

```text
Landmark-Recognition-Using-CNN/
│
├── landmark_recognition_kaggle.py
├── README.md
│
└── Output/
    ├── landmark_recognition_model.keras
    ├── landmark_class_names.pkl
    ├── best-weights.weights.h5
    └── submission.csv
```

## Future Enhancements

- Train the model using more landmark classes.
- Increase the number of training images.
- Experiment with transfer learning architectures such as ResNet and EfficientNet.
- Improve classification accuracy and F1-score.
- Optimize image preprocessing and model performance.
- Explore more advanced deep learning techniques for landmark recognition.

## Conclusion

This project demonstrates the use of Convolutional Neural Networks for landmark image classification using deep learning.

It covers the complete workflow, including dataset preparation, image preprocessing, data augmentation, CNN architecture development, model training, evaluation and prediction.

The implementation provides practical experience in computer vision, image classification and deep learning using Python, TensorFlow and Keras.

---

**Developed using Python | TensorFlow | CNN | Computer Vision | Kaggle**
