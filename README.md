# Quantum vs Classical CNN for Image Classification

This project compares the performance of **Classical Convolutional Neural Networks (CNNs)** and **Quantum Convolutional Neural Networks (QCNNs)** on the CIFAR-10 dataset. While CNNs are widely used for image classification, QCNNs offer the potential for faster training through quantum computing techniques.

## Overview
- **Dataset:** CIFAR-10 (60,000 32×32 color images, 10 classes)
- **Tools & Libraries:** Python, TensorFlow, Cirq, Matplotlib
- **Environment:** Google Colab

### Key Findings
- **CNN**:  
  - Precision: 0.780 | Recall: 0.780 | F1-score: 0.776  
  - Training time: ~90 minutes  
  - Higher accuracy, but longer computation time.
- **QCNN**:  
  - Precision: 0.285 | Recall: 0.298 | F1-score: 0.280  
  - Training time: ~49 seconds  
  - Much faster training, but lower classification accuracy.

These results highlight the trade-off between computational efficiency and accuracy in current QCNN implementations.

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/quantum-cnn-vs-qcnn.git
   cd quantum-cnn-vs-qcnn
2. Open the desired notebook in Google Colab.
3. Install dependencies:
    pip install tensorflow cirq matplotlib
4. Run all cells to train and evaluate the model.

References:
Krizhevsky, A. (2009). Learning multiple layers of features from tiny images.
Cong, I., Choi, S., & Lukin, M. D. (2019). Quantum Convolutional Neural Networks. Nature Physics.


Author: Kaashya Khandelwal
Course: CSCI 298: Quantum Computing — St. Olaf College

