# MNIST Digit Prediction Project

A machine learning project that uses TensorFlow/Keras to build a neural network for predicting handwritten digits from the MNIST dataset.

## 📋 Project Overview

This project implements a deep learning model to classify handwritten digits (0-9) using the famous MNIST dataset. The model achieves high accuracy in digit recognition and can be used for educational purposes or as a foundation for more complex computer vision projects.

## 🎯 Features

- **Deep Neural Network**: 3-layer neural network with ReLU activation
- **High Accuracy**: Achieves ~97% accuracy on test data
- **Easy to Use**: Simple interface for loading and predicting digits
- **Visualization**: Includes plotting capabilities for training history and sample predictions
- **Pre-trained Model**: Includes a saved model (`mnist_model.h5`) ready for inference

## 🏗️ Model Architecture

```
Input Layer: Flatten(28x28) → 784 neurons
Hidden Layer 1: Dense(128) with ReLU activation
Hidden Layer 2: Dense(32) with ReLU activation  
Output Layer: Dense(10) with Softmax activation
```

## 📊 Model Performance

- **Training Accuracy**: ~99.7%
- **Validation Accuracy**: ~97.5%
- **Test Accuracy**: Achieved high accuracy on unseen data
- **Training Epochs**: 25 epochs with validation split of 0.2

## 🚀 Quick Start

### Prerequisites

- Python 3.7+
- Jupyter Notebook
- Required packages (see requirements.txt)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/HashirLodhi/Mnist-Prediction.git
cd Mnist-Prediction
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the notebook:
```bash
jupyter notebook "Mnist Prediction.ipynb"
```

## 📁 Project Structure

```
Mnist-Prediction/
├── Mnist Prediction.ipynb    # Main Jupyter notebook with training code
├── mnist_model.h5           # Pre-trained model weights
├── requirements.txt         # Python dependencies
└── README.md               # This file
```

## 🔧 Usage

### Training the Model

1. Open `Mnist Prediction.ipynb` in Jupyter Notebook
2. Run all cells to train the model from scratch
3. The model will be saved as `mnist_model.h5`

### Using Pre-trained Model

```python
import tensorflow as tf
from tensorflow import keras

# Load the pre-trained model
model = keras.models.load_model('mnist_model.h5')

# Make predictions on new data
predictions = model.predict(your_image_data)
predicted_digit = predictions.argmax(axis=1)
```

## 📈 Training Process

The model training includes:
- Data normalization (pixel values scaled to 0-1)
- 25 training epochs
- 20% validation split
- Adam optimizer
- Sparse categorical crossentropy loss
- Accuracy monitoring

## 🎨 Visualizations

The notebook includes several visualizations:
- Sample digit images from the dataset
- Training and validation loss curves
- Training and validation accuracy curves
- Individual digit predictions

## 🔍 Model Details

- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Crossentropy
- **Metrics**: Accuracy
- **Input Shape**: (28, 28) grayscale images
- **Output**: 10 classes (digits 0-9)

## 🤝 Contributing

Feel free to contribute to this project by:
- Improving model architecture
- Adding data augmentation
- Implementing different optimizers
- Adding more visualizations
- Creating a web interface

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Hashir Lodhi**
- GitHub: [@HashirLodhi](https://github.com/HashirLodhi)

## 🙏 Acknowledgments

- MNIST dataset creators
- TensorFlow/Keras team
- Machine learning community

---

⭐ If you found this project helpful, please give it a star!
