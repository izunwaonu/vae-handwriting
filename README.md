# Handwritten Character Generation using Variational Autoencoder (VAE)

This project implements a **Variational Autoencoder (VAE)** for generating handwritten English characters using the **EMNIST Letters** dataset. It is completed as part of a Master's-level Machine Learning assignment.

---

## Project Overview

The goal of this project is to:
- Learn a compact, latent representation of handwritten characters using a VAE
- Reconstruct and generate new handwritten characters from this latent space
- Evaluate and visualize how well the model performs on unseen data

---

## Methodology

### 1. Dataset
- **Source**: EMNIST Letters (from `torchvision.datasets`)
- **Type**: Grayscale handwritten characters (A–Z)
- **Format**: 28×28 pixel images
- **Classes**: 26 (labeled as 1–26, corresponding to A–Z)
- The dataset was split into **70% training**, **15% validation**, and **15% testing**.

### 2. Model Architecture: VAE
- **Encoder**: Fully connected layers (input → hidden → mean/logvar)
- **Latent Space**: 20-dimensional vector
- **Decoder**: Fully connected layers (latent → hidden → reconstructed image)
- **Loss Function**: Binary Cross-Entropy + KL Divergence

### 3. Training
- **Optimizer**: Adam
- **Learning Rate**: 0.001
- **Epochs**: 10
- **Framework**: PyTorch
- Loss decreased consistently across epochs

---

## Results

### Reconstructions
The VAE learns to reconstruct test images with good fidelity:
- Top row: original input images
- Bottom row: reconstructed versions from the latent space

### Generations
The VAE can also generate **new characters** by sampling from the learned latent space, showing its generative ability.

---

## Installation & Setup

### 1. Clone and Set Up
```bash
git clone https://github.com/izunwaonu/vae-handwriting.git
cd vae-handwriting
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install torch torchvision matplotlib scikit-learn notebook
```

### 2. Run the Notebook
```bash
jupyter notebook
```
Then open `vae_handwriting.ipynb` and run the cells from top to bottom.

## Project Structure

```
vae-handwriting/
├── data/                     # Automatically downloaded EMNIST dataset
├── venv/                     # Virtual environment (excluded in .gitignore)
├── vae_handwriting.ipynb     # Full notebook: training + visualization
├── README.md                 # This project report
└── .gitignore               # Ignoring venv/, __pycache__, etc.
```

## Technologies Used

- Python 3
- PyTorch
- torchvision
- matplotlib
- scikit-learn
- Jupyter Notebook

## Files to Ignore (.gitignore)

The following files and directories are excluded from version control:

```
# Virtual environment
venv/

# Downloaded data
data/

# Python cache
__pycache__/
*.pyc

# Jupyter checkpoints
.ipynb_checkpoints/

# IDE files
.vscode/
.idea/
```

## License

For academic and research purposes only.

© 2025 - [@izunwaonu](https://github.com/izunwaonu) (Master's Program, Vietnam)

---

**Author**: [@izunwaonu](https://github.com/izunwaonu)