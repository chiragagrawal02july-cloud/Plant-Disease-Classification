# Plant Disease Classification Using Deep Learning

## Project Overview

This project focuses on classifying plant leaf diseases using image classification techniques. A traditional Machine Learning model and a Convolutional Neural Network (CNN) are developed and evaluated to compare their performance.

The project uses the PlantVillage dataset and focuses on four Tomato leaf categories.

## Dataset

- Dataset: PlantVillage
- Total original dataset categories: 39
- Selected categories: 4 Tomato classes
- Total selected images: 6,627
- Image size for CNN: 128 × 128 pixels

### Selected Classes

1. Tomato Bacterial Spot
2. Tomato Early Blight
3. Tomato Late Blight
4. Tomato Healthy

## Models Implemented

### 1. HOG + Logistic Regression (Baseline)

- Extracted Histogram of Oriented Gradients (HOG) features.
- Used Logistic Regression for classification.
- Image size: 64 × 64 pixels.

### 2. Convolutional Neural Network (CNN)

- Built a custom CNN using PyTorch.
- Used three convolutional blocks with ReLU activation and Max Pooling.
- Applied Dropout for regularization.
- Trained for 10 epochs.
- Image size: 128 × 128 pixels.

## Model Performance

| Metric | HOG + Logistic Regression | CNN |
|---|---:|---:|
| Accuracy | 77.49% | 93.27% |
| Precision | 73.51% | 93.69% |
| Recall | 73.39% | 91.13% |
| Macro F1-Score | 73.38% | 92.10% |

The CNN achieved better performance than the traditional HOG + Logistic Regression baseline.

## Project Structure

```text
Phase-3_Capstone_Project/
│
├── Dataset/
│   └── Plant_Village/
│
├── Models/
│   ├── hog_logistic_regression.joblib
│   └── Plant_disease_cnn.pth
│
├── Notebooks/
│   ├── Plant_disease_classification.ipynb
│   └── Baseline_Model.ipynb
│
├── Results/
│   ├── Model_Comparison.csv
│   └── Baseline_classification_report.csv
│
└── README.md
```

## Technologies Used

- Python
- PyTorch
- Scikit-learn
- Scikit-image
- NumPy
- Pandas
- Matplotlib
- PIL

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the project in Jupyter Notebook.
4. Run `Baseline_Model.ipynb` for the baseline model.
5. Run `Plant_disease_classification.ipynb` for CNN training and evaluation.

## Conclusion

The experiment demonstrates that a CNN can learn useful visual features directly from plant leaf images and outperform a traditional HOG-based Logistic Regression model on this four-class classification task.

The project provides practical experience in image preprocessing, feature extraction, deep learning, model evaluation, and performance comparison.