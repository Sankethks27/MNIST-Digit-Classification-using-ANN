# MNIST Digit Classification using ANN

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![MNIST](https://img.shields.io/badge/Dataset-MNIST-blue)

A beginner-friendly deep learning project that classifies handwritten digits (0–9) using an **Artificial Neural Network (ANN)** built with **TensorFlow and Keras**. The project covers exploring the MNIST dataset, visualizing sample images, preprocessing the data, training a neural network, and evaluating it on unseen test images.

## Results at a glance

| Metric | Value |
| --- | --- |
| **Test accuracy** | **97.46%** |
| Training epochs | 5 |
| Batch size | 32 |
| Training samples | 60,000 |
| Test samples | 10,000 |

> The test accuracy is the value printed by the training notebook (`0.9746000170707703`). Results may vary slightly when retraining.

## Project overview

The **MNIST** dataset consists of **70,000 grayscale handwritten-digit images**, each **28 × 28 pixels**. The goal is to learn patterns in the images and predict one of **10 classes**, corresponding to the digits **0 through 9**.

This repository contains two Jupyter notebooks:

1. **Understanding and Visualizing MNIST Dataset** — loads the dataset, checks its dimensions, and displays example digits with Matplotlib.
2. **Training a Neural Network using Tensorflow on MNIST Dataset** — normalizes images, one-hot encodes labels, builds and trains the ANN, and evaluates test accuracy.

## Tech stack

- **Python** — programming language
- **TensorFlow / Keras** — neural network construction, training, and evaluation
- **Matplotlib** — sample digit visualization
- **Jupyter Notebook** — interactive experiments

## Dataset and preprocessing

| Property | Description |
| --- | --- |
| Dataset | MNIST handwritten digits |
| Training set | 60,000 images |
| Test set | 10,000 images |
| Image dimensions | 28 × 28 pixels |
| Channels | 1 (grayscale) |
| Classes | 10 (digits 0–9) |

Before training, the notebook:

1. **Normalizes pixel values** from `0–255` to `0–1` by dividing by `255.0`.
2. **One-hot encodes labels** using `to_categorical(..., 10)`.
3. **Flattens images** from `28 × 28` into `784` features inside the model.

## Model architecture

```text
Input: grayscale image (28 × 28)
                |
            Flatten
                |
       784 input features
                |
       Dense (128, ReLU)
                |
       Dense (10, Softmax)
                |
   Predicted digit (0–9)
```

| Layer | Configuration | Purpose |
| --- | --- | --- |
| Input | `(28, 28)` | Accept an MNIST image |
| Flatten | `784` features | Convert the image into a 1D vector |
| Dense | 128 units, ReLU | Learn nonlinear patterns |
| Dense | 10 units, Softmax | Output class probabilities |

**Training configuration:** Adam optimizer, categorical cross-entropy loss, accuracy metric, **5 epochs**, and **batch size 32**.

## Training and evaluation

The model was built with the following Keras configuration:

```python
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Input, Flatten, Dense

model = Sequential([
    Input(shape=(28, 28)),
    Flatten(),
    Dense(128, activation="relu"),
    Dense(10, activation="softmax")
])

model.compile(
    optimizer="adam",
    loss="categorical_crossentropy",
    metrics=["accuracy"]
)

model.fit(x_train, y_train, epochs=5, batch_size=32)
test_loss, test_acc = model.evaluate(x_test, y_test)
print(f"Test accuracy: {test_acc:.4f}")
```

The saved notebook output reports **97.46% test accuracy**. The final epoch's displayed training accuracy was **98.59%**.

## Repository structure

```text
MNIST-Digit-Classification-using-ANN/
├── README.md
└── MNIST Digit Classification using ANN/
    ├── MNIST Digit Classification using ANN.pdf
    ├── Understanding and Visualizing MNIST Dataset/
    │   └── 1750853856964-VisualizingMnist.ipynb
    └── Training a Neural Network using Tensorflow on MNIST Dataset/
        └── 1750853921532-MnistNeuralNetwork.ipynb
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Sankethks27/MNIST-Digit-Classification-using-ANN.git
cd MNIST-Digit-Classification-using-ANN
```

### 2. Install dependencies

Have Python 3 and Jupyter Notebook installed, then install the libraries used by the notebooks:

```bash
python -m pip install tensorflow matplotlib notebook
```

### 3. Open the notebooks

```bash
jupyter notebook
```

In the Jupyter file browser, open `MNIST Digit Classification using ANN/` and choose:

- `Understanding and Visualizing MNIST Dataset/1750853856964-VisualizingMnist.ipynb` to explore sample images.
- `Training a Neural Network using Tensorflow on MNIST Dataset/1750853921532-MnistNeuralNetwork.ipynb` to train and evaluate the ANN.

Run each notebook's cells from top to bottom. **MNIST downloads automatically** the first time it is loaded, so an internet connection may be required for the initial run.

## Key learnings

- Loading and exploring image datasets with TensorFlow
- Visualizing grayscale samples with Matplotlib
- Normalization and one-hot encoding for classification
- Building a feedforward ANN with Keras `Sequential`
- Training with Adam and categorical cross-entropy
- Evaluating classification performance on a held-out test set

## Possible future improvements

- Compare the ANN with a Convolutional Neural Network (CNN)
- Plot training and validation accuracy/loss curves
- Add a confusion matrix and per-class metrics
- Save and reload trained model weights
- Build a simple interface for predicting uploaded handwritten digits

## Author

**[Sankethks27](https://github.com/Sankethks27)**

Explore the source notebooks and documentation in the [GitHub repository](https://github.com/Sankethks27/MNIST-Digit-Classification-using-ANN).

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
