# Alzheimer's Disease Classification Using Deep Learning

This repository presents the implementation, training, and evaluation of multiple deep learning models for early-stage Alzheimer's Disease (AD) detection using MRI data. The work aligns with the research findings reported in the study *“Classification of Alzheimer’s Disease using MRI Data Based on Deep Learning Techniques”

---

## 📘 Project Overview

The objective of this project is to classify MRI brain images into two categories:

- **Demented**  
- **Non-Demented**

Five deep learning architectures were designed and evaluated to determine the most effective model in terms of accuracy, precision, recall, and computational efficiency:

1. **CNNs-without-Aug**
2. **CNNs-with-Aug**
3. **CNN-LSTM-with-Aug**
4. **CNN-SVM-with-Aug**
5. **Transfer Learning (VGG16-SVM-with-Aug)**

---

## 📂 Dataset

The dataset, sourced from Kaggle (originally derived from ADNI), includes **6400 MRI images** across four classes:

- Mild-Demented  
- Moderate-Demented  
- Very-Mild-Demented  
- Non-Demented  

For binary classification:

- **Demented** = combination of all three dementia classes  
- **Non-Demented** = intact cognitive function  

An **80/20 split** was used for training and testing after preprocessing (resizing, normalization, labeling).

---

## 🧠 Implemented Models

### **1. CNNs-without-Aug**
Baseline convolutional neural network without augmentation.  
Includes Conv2D, MaxPooling, Dropout, and Dense layers.

### **2. CNNs-with-Aug**
Extends the base CNN with real-time data augmentation using Keras’ `ImageDataGenerator`:
- Rotation  
- Zoom  
- Flips  
- Shifts  

Improves generalization and combats overfitting.

### **3. CNN-LSTM-with-Aug**
A hybrid architecture combining:
- **CNN** for spatial feature extraction  
- **LSTM** for enhanced feature integration  

This configuration significantly increases predictive accuracy.

### **4. CNN-SVM-with-Aug**
Replaces the final dense classifier with an SVM layer using:
- L2 regularization  
- Squared hinge loss  

Provides sharper decision boundaries.

### **5. VGG16-SVM-with-Aug**
A transfer-learning setup:
- VGG16 pretrained weights for feature extraction  
- SVM classifier built on extracted embeddings

---

## 📏 Evaluation Metrics

Each model was evaluated using:

- **Accuracy**  
- **Precision**  
- **Recall (Sensitivity)**  
- **Specificity**  
- **F1-Score**  
- **Training & Testing Time**  

These metrics provide a complete view of model performance and reliability.

---

## 📊 Experimental Results

### **Summary of Performance**

| Model | Accuracy | Precision | Recall | F1-Score | Specificity |
|-------|----------|-----------|--------|----------|-------------|
| **CNN-LSTM-with-Aug** | **99.92%** | **100%** | 99.50% | 99.70% | **100%** |
| **CNNs-with-Aug** | 99.61% | **100%** | 97.39% | 98.70% | **100%** |
| **CNNs-without-Aug** | 99.22% | **100%** | 95.00% | 97.39% | **100%** |
| **CNN-SVM-with-Aug** | 99.14% | **100%** | 94.00% | 97.10% | **100%** |
| **VGG16-SVM-with-Aug** | 98.67% | **100%** | 91.20% | 95.39% | **100%** |

### 🏆 Best Performing Model: **CNN-LSTM-with-Aug**

- Highest accuracy  
- Perfect precision and specificity  
- Most stable across all metrics  
- Most effective for early AD detection

## 🔍 Key Insights

- Data augmentation considerably improves generalization.  
- CNN-LSTM hybrids effectively capture richer feature representations.  
- SVM-based classifiers provide strong precision but lower recall.  
- Transfer learning is effective but underperforms compared to custom-built networks.  
- The **CNN-LSTM-with-Aug** model consistently achieves superior results.

---

## 🧾 Conclusion

This project demonstrates the strong potential of deep learning for MRI-based Alzheimer’s Disease detection. The **CNN-LSTM-with-Aug** architecture delivered the highest performance, making it a strong candidate for future clinical decision-support systems.

Further improvements could include:
- Attention mechanisms  
- 3D CNNs for volumetric MRI  
- Multimodal image fusion (MRI + PET)  

