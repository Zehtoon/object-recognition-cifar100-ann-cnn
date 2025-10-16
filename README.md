# 🧠 Object Recognition using ANN and CNN on CIFAR-100



---

## 📘 Project Overview
This project explores the implementation and comparison of **Artificial Neural Networks (ANN)** and **Convolutional Neural Networks (CNN)** for **object recognition** on the CIFAR-100 dataset.  
The objective is to classify images into 100 distinct object categories using Python-based machine learning frameworks.

The experiment demonstrates how **CNNs outperform ANNs** in tasks involving complex image data due to their spatial feature extraction and hierarchical pattern learning.

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Used CIFAR-100 dataset: 50,000 training and 10,000 testing samples.  
- Handled **fine** (100 classes) and **coarse** (20 classes) labels.  
- Converted labels to categorical format using `keras.utils.to_categorical`.  
- Split training data further into **training** and **validation** subsets.  
- Libraries: NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, TensorFlow/Keras.

---

### 2. Models Implemented

#### 🧩 Artificial Neural Network (ANN)
- Flatten → Dense(3000, ReLU) → Dense(1000, ReLU) → Dense(Output, Softmax)
- Optimizer: SGD  
- Loss: Categorical Cross-Entropy  
- Metrics: Accuracy  
- Trained for 20 epochs  

#### 🧠 Convolutional Neural Network (CNN)
- Conv2D(32, 3x3, ReLU)  
- MaxPooling2D(2x2)  
- Conv2D(64, 3x3, ReLU)  
- MaxPooling2D(2x2)  
- Flatten → Dense(256, ReLU) → BatchNormalization → Dense(Output, Softmax)  
- Optimizer: SGD  
- Loss: Categorical Cross-Entropy  
- Trained for 20 epochs  

---

## 📊 Results

| Model | Training Accuracy | Validation Accuracy | Key Observation |
|--------|--------------------|----------------------|-----------------|
| ANN | ~25% | ~22% | Struggles with high-dimensional image data |
| CNN | ~90% | ~50% | Learns spatial features effectively |

- **CNN outperformed ANN** in all key metrics (accuracy, precision, recall, F1-score).  
- Confusion matrices show stronger diagonal dominance for CNN → higher correct classification rate.  
- Visualization confirmed CNN’s better generalization on unseen data.

---

## 🧠 Analysis & Key Learnings
- CNNs handle spatial hierarchies and pixel relationships much better than ANNs.  
- Batch normalization improves training stability.  
- Transfer learning or deeper architectures (ResNet, VGG) could further boost performance.  

---

## 🛠️ Technologies Used
- Python  
- TensorFlow / Keras  
- NumPy / Pandas  
- Matplotlib / Seaborn  
- Scikit-learn  

---

## 🔗 Future Work
- Implement Transfer Learning using pre-trained models (e.g., ResNet, VGG16).  
- Experiment with advanced optimizers (RMSprop, Adam).  
- Apply on CIFAR-10 or ImageNet for broader comparison.

---

## 📈 Visuals
Include plots such as:
- Accuracy vs. Loss curves for ANN and CNN  
- Confusion Matrices  
- Sample “Actual vs Predicted” image visualizations
