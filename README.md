# AI-LearningLab

This repository collects my experiments on Artificial Intelligence and related topics. I use it to learn by building small projects, testing ideas, and writing down what I find.

## Contents

- **`Test.ipynb`** — Handwritten digit classification with a Convolutional Neural Network (CNN).
  - Dataset: MNIST (60,000 training images, 10,000 test images, 28x28 grayscale).
  - Framework: PyTorch (trained on an NVIDIA RTX 4070 Super with CUDA).
  - The notebook covers data loading, the CNN architecture, training with data augmentation, evaluation, and a small Tkinter app to draw a digit and classify it.
  - The trained model is saved in `modello_cifre.pth`.
- **`main.py`** — A placeholder script for quick tests.
- **`Estensioni_file`** — Notes about file extensions used in this repository.
- **`Comandi_Terminale`** — Notes about terminal commands.

## Getting started

```bash
# Activate the virtual environment (PowerShell)
.\.venv\Scripts\Activate.ps1

# Install the dependencies
pip install -r requirements.txt

# Start Jupyter and open Test.ipynb
jupyter notebook
```

The MNIST dataset is downloaded automatically by the notebook into `dati/`. This folder is not tracked by Git.

## Notes

- Experiments are written in Italian, while the repository documentation is in English.
- New experiments will be added over time as I continue learning.
