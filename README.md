# Food Image Classification using PyTorch and MobileNetV2

A Deep Learning project that classifies food images into five categories using **PyTorch** and **MobileNetV2 Transfer Learning**.

## Project Overview

This project implements a food image classification system capable of recognizing five food categories:

- Apple
- Banana
- Tomato
- Bread Roll
- Cheese

The project uses a pretrained MobileNetV2 model trained on ImageNet. Its feature extraction layers are frozen, while the final classification layer is replaced and trained for our five food categories.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Pillow
- Scikit-learn
- Jupyter Notebook

## Dataset

**Source:** [Grocery Images - 5 Classes](https://huggingface.co/datasets/Primusvandalus/grocery-images-5class)

- Total images: 1,340
- Number of classes: 5
- Image size: 224 × 224
- Dataset split:

| Split | Images | Percentage |
|---|---:|---:|
| Training | 938 | 70% |
| Validation | 201 | 15% |
| Testing | 201 | 15% |
| **Total** | **1,340** | **100%** |

The dataset is downloaded locally and excluded from this GitHub repository.

## Model Architecture

**MobileNetV2 Transfer Learning**

1. Load pretrained MobileNetV2 weights.
2. Freeze the feature extraction layers.
3. Replace the final classifier with a new fully connected layer containing five output classes.
4. Train the classifier using the food image dataset.

### Training Configuration

| Parameter | Value |
|---|---|
| Model | MobileNetV2 |
| Input size | 224 × 224 |
| Batch size | 32 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Loss function | CrossEntropyLoss |
| Training epochs | 5 |
| Device | CPU |

This project uses **feature extraction**, not full model fine-tuning.

## Model Evaluation

The trained model was evaluated using the held-out test dataset.

| Metric | Result |
|---|---:|
| Test Accuracy | **88.06%** |
| Test Loss | 0.4921 |
| Macro F1-score | 0.88 |
| Weighted F1-score | 0.88 |

### Classification Report

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Apple | 0.97 | 0.84 | 0.90 |
| Banana | 0.95 | 0.90 | 0.92 |
| Tomato | 0.89 | 0.82 | 0.85 |
| Bread Roll | 0.88 | 0.92 | 0.90 |
| Cheese | 0.75 | 0.92 | 0.83 |

### Misclassification Analysis

The evaluation revealed some confusion between food categories, particularly:

- Apple and tomato images.
- Cheese and other food categories.
- Images with unusual presentations, complex backgrounds, or multiple objects.

These observations provide opportunities for future improvements through fine-tuning and data augmentation.

## Model Saving and Inference

The trained model checkpoint contains:

- Model state dictionary
- Class names
- Image size

The project also includes a reusable `predict_food()` function that:

1. Loads an input image.
2. Applies the required preprocessing.
3. Performs model inference.
4. Returns the predicted food category and confidence score.

## Project Structure

```text
Food_Image_Classification/
│
├── dataset/
│   └── .gitkeep
│
├── notebooks/
│   └── food_classification.ipynb
│
├── models/
│   └── .gitkeep
│
├── outputs/
│   └── .gitkeep
│
├── README.md
├── requirements.txt
└── .gitignore
```

Note: Dataset files and trained model weights are excluded from GitHub.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Shinee25/Food_Image_Classification-DL_Project-.git
```

### 2. Navigate to the project

```bash
cd Food_Image_Classification-DL_Project-
```

### 3. Create and activate the Conda environment

```bash
conda create -n nutrifit python=3.12
conda activate nutrifit
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Download the dataset

Download the dataset from the Hugging Face dataset source and place it in the project's `dataset/` directory.

### 6. Run the notebook

Open `notebooks/food_classification.ipynb` in Jupyter Notebook or VS Code and execute the cells in order.

## Future Improvements

- Fine-tune MobileNetV2 feature extraction layers.
- Experiment with other CNN architectures.
- Improve classification performance through data augmentation.
- Build a web-based food image classification application.
- Deploy the model using FastAPI and Docker.

## Author

**Shinee25**

GitHub: [Shinee25](https://github.com/Shinee25)

---

*This project was developed as a practical Deep Learning project to explore computer vision, transfer learning, model evaluation, and image inference using PyTorch.*