# Project I: Benchmarking Sequential CNN and ResNet-18 Performances

## 📖 Overview
This repository contains the source code and documentation for **Project I (IT3910E)** at the Hanoi University of Science and Technology (HUST). The project is divided into two main phases:
1. Solving algorithmic, data structure, and data processing problems on the Hustack system.
2. Benchmarking the performance of a standard Sequential CNN against a Deep Residual Network (ResNet-18) for image classification tasks.

## 👨‍💻 Author
- **Name:** Nguyen Duc Manh
- **Student ID:** 20235525
- **Email:** manh.nd235525@sis.hust.edu.vn
- **Mentor:** Nguyen Quoc Tuan

---

## 🛠 Part 1: Hustack System Problems
This section contains Python implementations for various algorithmic challenges completed over an 8-week period. Key areas covered include:
- **Basic Programming & Data Processing:** String manipulation, sequence handling, formatting, and mathematical logic.
- **Algorithms:** Backtracking (configurations, Sudoku) and Dynamic Programming (combinations, Fibonacci).
- **Data Structures:** Stacks, Queues, Linked Lists, Trees (General Trees, BST), and Hashing operations.
- **Graph Theory:** DFS, BFS, Dijkstra (shortest path), Kruskal (MST), and Dinic's algorithm (Max Flow).

---

## 🧠 Part 2: Deep Learning Benchmarking
This phase focuses on the implementation and performance comparison of two distinct neural network architectures on the **MNIST** (28x28 grayscale) and **CIFAR-10** (32x32 RGB) datasets.

### Models Implemented
1. **Approach 1: Sequential CNN (TensorFlow/Keras)**
   - A standard 5-layer convolutional neural network architecture.
   - Features alternating convolutional (3x3 kernels) and max-pooling layers, followed by a dense classification head with Dropout (0.5).
   - Utilizes simple scaling normalization ($X/255.0$).

2. **Approach 2: ResNet-18 (PyTorch)**
   - A deeper 18-layer architecture leveraging Residual Blocks (skip connections) to overcome the vanishing gradient problem.
   - Incorporates Batch Normalization for training stability and Global Average Pooling to reduce parameter counts.
   - Utilizes zero-centered standardization.

### 📊 Experimental Results

| Dataset | Sequential CNN Accuracy | ResNet-18 Accuracy |
| :--- | :---: | :---: |
| **MNIST** | 99.23% | **99.27%** |
| **CIFAR-10**| 69.34% | **75.06%** |

### 🔍 Key Findings
- **Simple Datasets:** Both architectures achieve near-perfect accuracy (>99.2%) on MNIST, indicating that shallow models are highly efficient for straightforward spatial features and minimal noise.
- **Complex Datasets:** On the CIFAR-10 dataset, ResNet-18 significantly outperforms the Sequential CNN (+5.72%). The use of skip connections and batch normalization allows ResNet-18 to extract more robust representations from high-variance, multi-channel images without degrading.

---

## ⚙️ Dependencies
To run the notebooks and scripts in this repository, you will need the following libraries:
- Python 3.x
- TensorFlow / Keras (for the Sequential CNN approach)
- PyTorch / torchvision (for the ResNet-18 approach)
- NumPy
- Scikit-learn
- Matplotlib

## 🚀 How to Run
*(Bạn có thể bổ sung thêm các bước chạy code cụ thể của bạn tại đây, ví dụ: `jupyter notebook source.ipynb` hoặc `python train.py`...)*