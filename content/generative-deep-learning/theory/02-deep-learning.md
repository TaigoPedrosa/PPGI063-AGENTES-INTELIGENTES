# Ch. 2 · Deep learning

The building blocks that every generative model in this section uses: a multilayer perceptron (MLP), activation functions, and how a network learns. The running example is an image classifier for CIFAR-10.

**Main topics**

- What a perceptron is and how layers stack into an MLP.
- Dense layers and where the parameters are.
- Activation functions: ReLU, LeakyReLU, sigmoid, softmax.
- Loss, optimizer (Adam), batches and epochs.
- Convolutional networks: filters, stride and padding, batch normalization, dropout.
- The book's CNN on CIFAR-10: 71.5% accuracy vs. 49.0% for the MLP.

## Why deep learning?

Generative modeling works on **unstructured data**: images, text, audio. A single pixel or character carries almost no meaning on its own, so the useful features have to be learned. Deep learning stacks many layers, and each layer builds higher-level features from the layer below. That makes it the natural tool for this kind of data.

## What is an MLP?

![MLP architecture for CIFAR-10](figures/dl-mlp.jpg)

| Term | Meaning |
|---|---|
| Perceptron | One neuron: sums inputs × weights + bias, then applies an activation |
| Multilayer | Neurons stacked in layers: input, hidden and output |
| Dense layer | Every neuron is connected to every neuron in the previous layer |

The book's MLP for CIFAR-10 (32 × 32 × 3 color images, 10 classes):

```python
input_layer = layers.Input((32, 32, 3))
x = layers.Flatten()(input_layer)
x = layers.Dense(200, activation="relu")(x)
x = layers.Dense(150, activation="relu")(x)
output_layer = layers.Dense(10, activation="softmax")(x)
model = models.Model(input_layer, output_layer)
```

**Where the parameters are (646,260 in total):**

| Layer | Computation | Parameters |
|---|---|---|
| Dense 200 | 3,072 × 200 + 200 | 614,600 |
| Dense 150 | 200 × 150 + 150 | 30,150 |
| Dense 10 | 150 × 10 + 10 | 1,510 |

About **95%** of the weights are in the first layer, because flattening the image gives each of the 3,072 pixel values its own weight to every first-layer neuron.

## Activation functions

![ReLU, LeakyReLU and sigmoid](figures/dl-activations.jpg)

| Function | What it does | Where it is used |
|---|---|---|
| ReLU | Negative → 0, positive passes unchanged | Hidden layers |
| LeakyReLU | Negative → a small value `αx`, so neurons never stop learning | Hidden layers (common in GANs) |
| Sigmoid | Squashes any value into (0, 1) | Binary classification output |
| Softmax | Turns scores into probabilities that sum to 100% | Multi-class output |

## How the network learns

![Loss, optimizer and epochs](figures/dl-training.jpg)

```mermaid
flowchart LR
  B["Batch of 32 images"] --> F["Forward pass"] --> L["Loss<br/>how big is the error?"]
  L --> G["Gradients<br/>backpropagation"] --> O["Optimizer (Adam)<br/>adjusts the weights"]
  O --> B
```

1. **Loss** measures the size of the error. For classification it is the categorical cross-entropy.
2. The **optimizer** (Adam) adjusts the weights to reduce the loss, using the gradients from backpropagation.
3. **Epochs**: the book trains for 10 passes over the dataset, 32 images at a time.

**Analogy:** walking down a mountain in the dark. The gradient tells you which way is downhill, and the **learning rate** is the size of each step: too large and you overshoot, too small and you never arrive.

In the book, the MLP reaches **49.0%** accuracy on the test set, well above the 10% of random guessing.

## Convolutional neural networks

The MLP flattens the image, which throws away its spatial structure: a pixel's neighbors become just other entries in a list of 3,072 numbers. The group's CNN slides follow the book's next step.

### The problem: what is in this photo?

![A CIFAR-10 photo of a truck and three of the ten classes](figures/cnn-problem.jpg)

The task is the same as before: given a 32 × 32 color photo from CIFAR-10, choose **1 of 10 classes** (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck). In the example the answer is *truck*.

### The idea: the same window slides over the image

![A 3 × 3 filter applied at two positions produces an edge map](figures/cnn-sliding-filter.jpg)

A **convolution** multiplies a small filter (for example 3 × 3) pixel by pixel with a patch of the image and sums the result. The output is large and positive when the patch looks like the filter, and close to zero when it does not. Sliding the same filter over the whole image, left to right and top to bottom, produces a **feature map** that highlights one pattern, such as horizontal or vertical edges.

| Concept | Meaning |
|---|---|
| Filter (kernel) | The small window of weights; its values are learned during training |
| Weight sharing | The **same** filter is used at every position, so an edge is detected wherever it appears, with far fewer weights than a dense layer |
| `Conv2D` layer | A collection of filters; the output has one channel per filter |
| `strides = 2` | The filter moves 2 pixels at a time, halving height and width; used to shrink the image while adding channels |
| `padding = "same"` | Pads the border with zeros so that, with stride 1, the output has the same size as the input |

The output shape of a convolution with `padding = "same"` is `(height / stride, width / stride, filters)`.

### Batch normalization and dropout

| Layer | Problem it solves | How |
|---|---|---|
| **Batch normalization** | *Covariate shift*: as training changes the weights, each layer's input distribution drifts, which can make the gradients explode (the loss suddenly becomes `NaN`) | Normalizes each channel over the batch to mean 0 and variance 1, then rescales with two learned parameters (`γ`, `β`) |
| **Dropout** | *Overfitting*: the network memorizes the training set instead of generalizing | During training, a random fraction of units is set to 0, so no unit can be relied on alone; at prediction time nothing is dropped |

The book's analogies: covariate shift is a pile of books that becomes less stable with every gust of wind; dropout is a student practicing past exams with random formulas missing from their formula sheet, so they learn the principles instead of looking things up.

### The architecture: from the photo to the predicted class

![Photo → 4 convolutions → dense layer → softmax](figures/cnn-pipeline.jpg)

```python
input_layer = layers.Input((32, 32, 3))
x = layers.Conv2D(filters=32, kernel_size=3, strides=1, padding="same")(input_layer)
x = layers.BatchNormalization()(x)
x = layers.LeakyReLU()(x)
x = layers.Conv2D(filters=32, kernel_size=3, strides=2, padding="same")(x)
x = layers.BatchNormalization()(x)
x = layers.LeakyReLU()(x)
x = layers.Conv2D(filters=64, kernel_size=3, strides=1, padding="same")(x)
x = layers.BatchNormalization()(x)
x = layers.LeakyReLU()(x)
x = layers.Conv2D(filters=64, kernel_size=3, strides=2, padding="same")(x)
x = layers.BatchNormalization()(x)
x = layers.LeakyReLU()(x)
x = layers.Flatten()(x)
x = layers.Dense(128)(x)
x = layers.BatchNormalization()(x)
x = layers.LeakyReLU()(x)
x = layers.Dropout(rate=0.5)(x)
output_layer = layers.Dense(10, activation="softmax")(x)
model = models.Model(input_layer, output_layer)
```

| Stage | Output shape | Parameters | Role |
|---|---|---|---|
| Photo | 32 × 32 × 3 | 0 | Input |
| Conv 32, stride 1 (+ BN) | 32 × 32 × 32 | 896 + 128 | Local clues: edges, colors |
| Conv 32, stride 2 (+ BN) | 16 × 16 × 32 | 9,248 + 128 | Halves the resolution |
| Conv 64, stride 1 (+ BN) | 16 × 16 × 64 | 18,496 + 256 | Combines clues into parts |
| Conv 64, stride 2 (+ BN) | 8 × 8 × 64 | 36,928 + 256 | Halves again |
| Flatten | 4,096 | 0 | |
| Dense 128 (+ BN, dropout 0.5) | 128 | 524,416 + 512 | Combines the clues |
| Dense 10 + softmax | 10 | 1,290 | One probability per class |
| **Total** | | **592,554** | 591,914 trainable, 640 non-trainable (BN statistics) |

Each convolution has `3 × 3 × channels_in × filters + filters` weights (e.g. `3 × 3 × 3 × 32 + 32 = 896`). The order *batch normalization → activation → dropout* is the book's mnemonic **BAD**.

### The result: 71.5% accuracy

![MLP 49.0% vs. CNN 71.5% on CIFAR-10, and an example error](figures/cnn-results.jpg)

| Model | Parameters | Test accuracy |
|---|---|---|
| MLP | 646,260 | 49.0% |
| CNN | 592,554 | **71.5%** |

The CNN has **fewer parameters** than the MLP but many more layers, and it gains 22.5 points only by changing the architecture. It still makes mistakes, for example predicting *horse* for a photo whose true label is *deer*.

### Why it matters for generative models

Convolutions (and their transposed version, which upsamples) are the building blocks of the generative models in the next chapters: the VAE encoder and decoder, the DCGAN, PixelCNN, the EBM energy function and the diffusion U-Net.
