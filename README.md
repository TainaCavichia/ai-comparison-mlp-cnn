# AI Comparison: MLP vs CNN

An academic project developed for the **Artificial Intelligence** course at the Federal University of ABC (UFABC), Brazil.

The goal of this project is to conduct an experimental comparison between two artificial neural network architectures for image classification: a fully connected **Multilayer Perceptron (MLP)** and a **Convolutional Neural Network (CNN)**.

The experiments use the **Quick, Draw!** dataset, which consists of hand-drawn sketches created by users.

## Objectives

- Implement and train an MLP architecture as a baseline model.
- Implement and train a CNN architecture to explore the spatial features of images.
- Compare the performance of both architectures on an image classification task.
- Investigate the impact of different architectural configurations and training parameters.
- Evaluate model performance using classification metrics and learning curves.

## Dataset

**Quick, Draw!** is a dataset provided by Google, containing millions of hand-drawn sketches organized into different categories.

This project uses a subset of the dataset, selecting specific categories to build a multiclass classification problem.

The images will undergo preprocessing to ensure compatibility with both MLP and CNN architectures.

Dataset source: [Google Quick, Draw! Dataset](https://github.com/googlecreativelab/quickdraw-dataset)

## Models

### 1. Multilayer Perceptron (MLP)

A fully connected neural network used as the baseline model.

Input images will be flattened into one-dimensional vectors before being fed into the network. Consequently, the MLP does not explicitly exploit the spatial structure of the pixels.

### 2. Convolutional Neural Network (CNN)

A convolutional neural network designed to process the spatial structure of images.

Convolutional and pooling layers will be used to extract relevant features from the sketches, followed by fully connected layers for classification.

**Both models will be implemented and trained from scratch, without using pre-trained networks or transfer learning.**

## Experimental Evaluation

The models will be evaluated and compared using the following classification metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

Training and validation loss and accuracy curves will also be analyzed, along with training time and convergence behavior.

Additional experiments may investigate the impact of different architectural configurations and hyperparameters, such as:

- Number of layers and neurons;
- Number of convolutional filters;
- Batch size;
- Number of training epochs;
- Optimizer and learning rate.

## Technologies

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Repository Structure

```text
ai-comparison-mlp-cnn/
│
├── data/
│   ├── raw/                  # Original dataset files
│   └── processed/            # Preprocessed data
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_mlp.ipynb
│   ├── 04_cnn.ipynb
│   └── 05_model_comparison.ipynb
│
├── results/
│   ├── figures/              # Plots and visualizations
│   └── metrics/              # Experimental metrics
│
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/ai-comparison-mlp-cnn.git

cd ai-comparison-mlp-cnn
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment:

**Linux/macOS:**

```bash
source venv/bin/activate
```

**Windows:**

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the dataset

Access the official Quick, Draw! repository and download the files corresponding to the categories selected for the experiments.

Place the downloaded files in the `data/raw/` directory.

### 5. Run the experiments

The notebooks are organized according to the main stages of the project. We recommend executing them in the following order:

1. Data exploration;
2. Data preprocessing;
3. MLP implementation and training;
4. CNN implementation and training;
5. Model comparison and evaluation.

## Reproducibility

All experiments will be documented with their respective configurations, including:

- Training, validation, and test splits;
- Model architectures;
- Training hyperparameters;
- Library versions.

Generated results and plots will be stored in the `results/` directory.

## Authors

Project developed as part of the Artificial Intelligence course at the Federal University of ABC (UFABC).

- Team member 1
- Team member 2
- Team member 3
