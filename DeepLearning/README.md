
# Deep Learning Capstone Project
This project builds, diagnoses and tunes **fully connected (Dense) neural networks** to classify CIFAR-10 images, **without CNNs**. Every decision is based on learning curves and controlled experiments that change one setting at a time. 

## Objective
 
The purpose of this project is to apply the **complete Deep Learning workflow** to an image classification problem:
 
1. **Build** several fully connected neural networks with TensorFlow/Keras.
2. **Compare** different network depths.
3. **Analyze** their learning behavior through the learning curves.
4. **Diagnose** training problems: underfitting, overfitting or unstable training.
5. **Tune** important hyperparameters and choose the best value for each one.
6. **Improve** the model with regularization techniques.
7. **Justify** the selection of the best model with evidence, and evaluate it once on the test set.

### How the hyperparameters were chosen
 
Starting from a simple baseline, each experiment changes **only one hyperparameter at a time** while keeping everything else the same. This way, any change in the results comes from that hyperparameter alone. The best value is kept, and the next experiment builds on it:
 
| Step | Hyperparameter tested | Values compared | Selected |
|---|---|---|---|
| 1 | Architecture (depth) | Shallow, Medium, Deep | Medium (256 → 128 → 64) |
| 2 | Learning rate | 0.01, 0.001, 0.0001, 0.00001 | 0.0001 |
| 3 | Batch size | 16, 32, 64, 128 | 128 |
| 4 | Optimizer | Adam, SGD + momentum | Adam |
| 5 | Activation function | ReLU, Leaky ReLU, Tanh | ReLU |
| 6 | Regularization | Dropout, Early Stopping, L2 | Dropout + Early Stopping |
| 7 | Batch Normalization | With, without | Without |
 
The best values are then combined into one **final model**, which is evaluated **once** on the test set.
 
The selection is based on:
- **Validation accuracy and validation loss**, to measure performance on unseen data.
- **The gap between training and validation**, to check for overfitting.
- **The shape of the learning curves**, to diagnose underfitting, overfitting or unstable training.


## Dataset
 
[CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html): 60,000 colour images of size 32 × 32 × 3 in 10 classes (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck).
 
| Set | Images |
|---|---|
| Training | 45,000 |
| Validation | 5,000 |
| Test | 10,000 |
 
**Preprocessing:**
- Pixel values scaled from 0–255 to 0–1.
- Each image flattened into a vector of 3,072 values, as input for the Dense layers.
- Labels kept as integers (0–9), using `sparse_categorical_crossentropy`.

## Final Model
 
| Hyperparameter | Value |
|---|---|
| Architecture | Dense 256 → 128 → 64 → 10 |
| Input | 3,072 values (flattened 32 × 32 × 3 image) |
| Hidden activation | ReLU |
| Output activation | Softmax |
| Loss | Sparse categorical cross-entropy |
| Optimizer | Adam |
| Learning rate | 0.0001 |
| Batch size | 128 |
| Dropout | 0.25 after each hidden layer |
| Early Stopping | patience 5, best weights restored |
| Max epochs | 100 |
 
**Result:** 50.5% validation accuracy and **51.35% test accuracy** (macro F1-score 0.506), compared with 40.5% for the baseline.
