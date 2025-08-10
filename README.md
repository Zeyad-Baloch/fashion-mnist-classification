
##  Fashion MNIST Image Classification with CNN

This project implements a **Convolutional Neural Network** in **TensorFlow** to classify grayscale images from the **Fashion MNIST dataset** into 10 clothing categories.  
It includes **data preprocessing, model training, evaluation, and visualization** of results.

---

##  Project Overview

The **Fashion MNIST** dataset is a modern replacement for the classic MNIST digit dataset, designed to be more challenging and representative of real-world classification problems.  
It contains **70,000 grayscale images (28×28 pixels)** across **10 fashion categories**.

In this project:
- Train a **deep CNN** to classify fashion items.
- Achieve competitive accuracy on both training and validation sets.
- Visualize **training curves** and **model predictions**.
- Demonstrate **end-to-end workflow**: dataset loading → preprocessing → model design → training → evaluation → prediction.

---

##  Dataset

**Fashion MNIST Classes**:
```

\['T-shirt/top', 'Trouser', 'Pullover', 'Dress', 'Coat',
'Sandal', 'Shirt', 'Sneaker', 'Bag', 'Ankle boot']

````

- **Training set**: 60,000 images  
- **Test set**: 10,000 images  
- Image size: **28×28×1** (grayscale)  

---

##  Model Architecture

```python
Sequential(
    Conv2D(32, (3,3), activation='relu', input_shape=(28,28,1)),
    MaxPooling2D((2,2)),
    Conv2D(64, (3,3), activation='relu'),
    MaxPooling2D((2,2)),
    Flatten(),
    Dense(128, activation='relu'),
    Dense(10, activation='softmax')
)
````

* **Optimizer**: Adam
* **Loss function**: Categorical Crossentropy
* **Metrics**: Accuracy
* **Epochs**: 10

---

##  Results

* The model successfully learns to distinguish between 10 classes of clothing items.
* Training and validation accuracy remain high, with minimal overfitting due to normalization and validation split.


---

##  Installation & Usage

#### 1. Clone Repository

```bash
git clone https://github.com/Zeyad-Baloch/fashion-mnist-classification.git
cd fashion-mnist-classification
```

#### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

**`requirements.txt`**:

```
numpy
matplotlib
tensorflow
```

#### 3. Run the Script

```bash
python fashion_mnist_classification.py
```

##  Contributing

Pull requests are welcome!
For major changes, please open an issue to discuss your ideas.

---

