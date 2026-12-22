# GAN – Black to Blonde Hair Translation

## 📌 Project Overview

This project focuses on image-to-image translation using Generative Adversarial Networks (GANs), specifically the CycleGAN architecture.

The main objective is to explore the transformation of human hair color from **black to blonde** using deep learning techniques and the CelebA face dataset.

## 🎯 Objectives

- Explore the CelebA face dataset.
- Understand and implement the CycleGAN architecture.
- Perform image-to-image translation.
- Experiment with black-to-blonde hair color transformation.
- Analyze the generated images.

## 🧠 Technologies Used

- Python
- PyTorch
- Torchvision
- Jupyter Notebook
- Deep Learning
- Generative Adversarial Networks (GAN)
- CycleGAN

## 📂 Project Structure

```text
GAN-Black-to-Blonde/
│
├── CelebAİnceleme.ipynb
├── pytorch-cyclegan_black_to_blonde.ipynb
├── README.md
│
├── dataset/
│   └── Dataset files (download separately)
│
└── output/
    └── Generated images and model outputs
```

*Note: The dataset and generated model files are not included in this repository.*

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/serifeocak/GAN-Black-to-Blonde.git
```

2. Navigate to the project directory:

```bash
cd GAN-Black-to-Blonde
```

3. Install the required dependencies according to the notebook:

```bash
pip install torch torchvision jupyter numpy matplotlib pillow
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the notebook:

`pytorch-cyclegan_black_to_blonde.ipynb`

## 🚀 Usage

- Prepare the required CelebA dataset.
- Configure the dataset and output paths in the notebook.
- Load the trained model weights if available.
- Run the notebook cells to perform the image transformation.

## 📊 Dataset

This project uses the CelebA (CelebFaces Attributes) dataset.

Dataset information:

https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html

The dataset must be downloaded separately.

## 👨‍💻 Project Status

This repository contains the project notebooks and implementation experiments for image-to-image translation using CycleGAN.

