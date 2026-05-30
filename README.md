# Neural Networks with TensorFlow & Keras

## Project Overview
This project demonstrates a basic multi-class image classification workflow using TensorFlow/Keras and a feed-forward neural network.

The notebook:
- Loads image data from a CSV dataset (`train.csv`).
- Preprocesses labels using One-Hot Encoding.
- Splits the dataset into training and testing sets.
- Builds a neural network using Keras.
- Trains the model using the Adam optimizer and categorical cross-entropy loss.
- Evaluates model performance and performs predictions on sample images.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow / Keras

## Dataset
The dataset contains:
- 28 × 28 grayscale digit images
- Labels representing digits 0–9
- Features flattened into 784 pixel columns

In the notebook, the first 300 samples are used for experimentation.

## Data Preprocessing
1. Load the CSV dataset.
2. Separate features and labels.
3. Convert labels into one-hot encoded vectors.
4. Split data into training and testing sets.

## Model Architecture

Input Layer:
- 784 features

Hidden Layers:
- Dense(128, activation='relu')
- Dense(256, activation='relu')

Output Layer:
- Dense(10, activation='softmax')

## Training Configuration

```python
model.compile(
    loss='categorical_crossentropy',
    optimizer='adam',
    metrics=['accuracy']
)
```

Training:

```python
model.fit(
    x_train,
    y_train,
    epochs=10,
    validation_data=(x_test, y_test)
)
```

## Evaluation
The notebook includes:
- Accuracy evaluation
- Prediction on sample images
- Visualization of digit images

## Project Structure

```text
├── Codeveda_LEVEL_3_Task_3_Neural_Networks_with_TensorFlow_Keras.ipynb
├── train.csv
└── README.md
```

## Notes
If labels are integer encoded with shape `(n_samples, 1)`, use:

```python
loss='sparse_categorical_crossentropy'
```

If labels are one-hot encoded with shape `(n_samples, 10)`, use:

```python
loss='categorical_crossentropy'
```

## Author
Created as part of a Neural Networks with TensorFlow/Keras learning project.
