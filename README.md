# Handwritten Digit Recognition with a Neural Network

A beginner-friendly deep learning project that recognizes handwritten digits (0–9) using the MNIST dataset. It trains and compares a dense neural network and a small convolutional neural network (CNN).

## Project objectives

- Load the MNIST dataset using `tf.keras.datasets.mnist`.
- Normalize pixel values to the 0–1 range.
- Display ten sample images with their labels.
- Train a dense network for five epochs with a validation split.
- Plot training and validation accuracy and loss.
- Train a CNN with two Conv2D layers and two MaxPooling2D layers.
- Compare both models using held-out test accuracy.
- Display up to five CNN misclassifications.

## Tech stack

- Python 3
- Google Colab / Jupyter Notebook
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib

## Run the project

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `handwritten_digit_recognition.ipynb`.
3. Select **Runtime → Run all**.
4. Allow the notebook to download MNIST and train both models.

For local use, install the dependencies:

```bash
pip install tensorflow numpy pandas matplotlib jupyter
```

Then launch Jupyter and open the notebook.

## Dataset

**MNIST handwritten digit database**, loaded using:

```python
tf.keras.datasets.mnist.load_data()
```

MNIST contains 28 × 28 grayscale images of handwritten digits from 0 to 9. The notebook uses the predefined training and test splits.

## Models

| Model | Architecture |
|---|---|
| Dense Neural Network | Flatten → Dense(128, ReLU) → Dense(10, softmax) |
| CNN | Conv2D → MaxPooling2D → Conv2D → MaxPooling2D → Flatten → Dense(128, ReLU) → Dense(10, softmax) |

Both models are trained for five epochs. A 10% validation split is taken from the training data. The test set is held out for final evaluation.

## Results

Run the notebook and replace the placeholders with your actual results.

| Model | Test accuracy |
|---|---:|
| Dense Neural Network | Add result |
| CNN | Add result |

**Better model:** Add the model with higher test accuracy.

**Difference:** Add the absolute difference in percentage points.

## Training plots

The notebook generates training and validation accuracy and loss plots for both models. Review the curves and describe whether they show signs of overfitting.

## Misclassification examples

The notebook displays up to five test images incorrectly classified by the CNN, including the true and predicted labels. Add a brief explanation of any patterns you notice.

## Project structure

```text
handwritten-digit-recognition/
├── handwritten_digit_recognition.ipynb
└── README.md
```

## Notes

- Test accuracy is measured on the held-out test set.
- Training and validation plots are generated for both models.
- Results are produced when the notebook is run; this README does not contain fabricated accuracy values.
