# Simple Neural Network in Go

This project builds a basic **feedforward neural network** entirely from scratch using Go (Golang). The goal is to understand the underlying mechanics of neural networks—such as matrix operations, activation functions, and backpropagation—without relying on high-level machine learning frameworks like TensorFlow or PyTorch.

The only external library used is **Gonum**, which provides efficient support for linear algebra operations.

The model is trained on the well-known **Iris dataset**, where it classifies flowers into three species using four input features: sepal length, sepal width, petal length, and petal width.

---

## Features

* **Built from First Principles**
  Implements the full neural network pipeline without abstraction-heavy libraries.

* **Flexible Network Design**
  Easily modify the number of input, hidden, and output neurons.

* **Efficient Matrix Computation**
  Uses `gonum/mat` for handling linear algebra operations.

* **Sigmoid Activation Function**
  Includes both the sigmoid function and its derivative.

* **Backpropagation Training**
  Clear implementation of gradient descent for updating weights.

---

## Prerequisites

* Go (version 1.24 or newer)
* Git (for cloning the repository)

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Animish-Sharma/go-simple-neural-network.git
cd go-simple-neural-network
```

### 2. Install dependencies

```bash
go mod tidy
```

---

## Running the Project

Execute the program using:

```bash
go run .
```

### What happens during execution:

1. Training data is loaded from `data/train.csv`
2. The network is trained for a fixed number of epochs
3. Test data is loaded from `data/test.csv`
4. Predictions are generated
5. Model accuracy is computed and displayed

### Sample Output:

```
Accuracy = 0.97
```

*Note: Accuracy may vary slightly due to random initialization of weights.*

---

## Code Overview

All main logic is implemented in `main.go`. Below is a breakdown of the core components.

---

### 1. Configuration (`neuralNetworkConfig`)

This struct defines the hyperparameters of the model:

```go
type neuralNetworkConfig struct {
    inputNeurons  int
    outputNeurons int
    hiddenNeurons int
    numEpochs     int
    learningRate  float64
}
```

---

### 2. Network Representation (`neuralNetwork`)

The model stores weights and biases between layers:

* `wHidden` → Input → Hidden weights
* `bHidden` → Hidden layer biases
* `wOut` → Hidden → Output weights
* `bOut` → Output layer biases

---

### 3. Initialization (`newNetwork`)

Initializes the network structure.
Weights are randomly assigned during training to break symmetry and allow learning.

---

### 4. Training Process (`train`)

Training involves:

* Random initialization of weights
* Iterative learning over multiple epochs
* Repeated calls to backpropagation
* Storing optimized weights after training

---

### 5. Backpropagation (`backpropagate`)

Each training step consists of two phases:

#### Forward Pass

Compute activations layer by layer:

* Hidden layer:

  * $Z_h = X \cdot W_h + b_h$
  * $A_h = \sigma(Z_h)$

* Output layer:

  * $Z_o = A_h \cdot W_o + b_o$
  * $A_o = \sigma(Z_o)$

---

#### Backward Pass

Adjust weights based on error:

* Error:

  * $E = Y - A_o$

* Compute gradients for output and hidden layers

* Update weights and biases using gradient descent scaled by the learning rate

---

### 6. Prediction (`predict`)

Runs a forward pass using trained weights to generate outputs for unseen data.

Returns probability scores across the three classes.

---

### 7. Utility Functions

* `sigmoid(x)` → activation function
* `sigmoidPrime(x)` → derivative used in training
* `makeInputandLabels()` → loads and parses CSV data
* `sumAlongAxis()` → helper for bias updates

---

## Data Format

Training and test data are stored in CSV format:

```csv
sepal_length,sepal_width,petal_length,petal_width,setosa,virginica,versicolor
0.08,0.66,0.0,0.04,1.0,0.0,0.0
```

* First 4 columns → input features
* Last 3 columns → one-hot encoded labels

---

## Contributions

Feel free to fork and experiment with the project.

Some ideas to explore:

* Changing the learning rate
* Modifying the number of hidden neurons
* Trying different activation functions

These changes can help you better understand how neural networks behave under different configurations.

