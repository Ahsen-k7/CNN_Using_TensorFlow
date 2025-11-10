**Professional CNN Implementation (MNIST)**

Status: Completed and Verified
Target: Multi-class Image Classification on MNIST

**Project Goal**

The primary goal was to implement a robust Convolutional Neural Network (CNN) from scratch using TensorFlow/Keras to classify handwritten digits from the MNIST dataset.

*Model Architecture Highlights*

Framework: TensorFlow 2.x / Keras
Layers: A standard CNN architecture featuring:
* Two pairs of Conv2D layers with ReLU activation.
* Two MaxPooling2D layers for dimension reduction.
* A Dropout Layer (p=0.5) in the dense block to prevent overfitting (a key regularization technique).
* Final Dense layer with softmax output.

**Code Structure & Best Practices**

The code is optimized for readability:

1. Modular Functions: Dedicated Python functions are used for data preprocessing (Normalization and One-Hot Encoding), ensuring clean and reusable code.
2. Clear Visualization: Includes plots of the training history (Accuracy/Loss) and visual checks of sample predictions on test data.

*Quick Start*

To run this project, you need Python and the required dependencies.

Installation

pip install tensorflow numpy matplotlib

Execution

1. Clone the repository and open the main notebook:
   git clone https://github.com/Ahsen-k7/CNN_Using_TensorFlow/new/main
2. Run all cells sequentially. The code will load the data, train the model, and display the final performance metrics and plots.

*Expected Performance*

After 10 epochs, the model consistently achieves:

Test Accuracy: ~99.0%
Test Loss: ~0.03

(See the generated plots in the notebook for detailed training dynamics.)










***

Would you like me to prepare any other documents for your GitHub repository, such as a short commit message for your first push?
