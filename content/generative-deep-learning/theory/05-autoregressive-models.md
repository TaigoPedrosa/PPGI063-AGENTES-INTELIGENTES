# Ch. 5 · Autoregressive models

Models that generate data **one element at a time**, each conditioned on everything generated before. Two examples, both run by the group: an LSTM that writes recipes and a PixelCNN that draws clothes.

**Main topics**

- The autoregressive loop: predict, sample, append, repeat.
- From RNNs to LSTM, and why a simple RNN forgets.
- Tokenization by word or by character.
- The LSTM cell: memory with gates.
- Recipe generation: data, architecture, training and temperature.
- PixelCNN: images as a sequence of pixels, masked convolutions.
- From the LSTM to today's LLMs.

## What is an autoregressive model?

![Text and image generated one element at a time](figures/ar-what-is.jpg)

Instead of generating the whole sample at once, the model breaks generation into a sequence of predictions: *given the context so far, what is the next element?* The sampled element is appended to the context and the process repeats.

```text
p(x) = p(x1) · p(x2 | x1) · p(x3 | x1, x2) · … · p(xn | x1, …, xn−1)
```

| | Autoregressive | VAE / GAN |
|---|---|---|
| Latent variable | None | Starts from a random vector |
| Generation | Element by element | Whole sample at once |
| Training | A classification task: predict the next element | Reconstruction or adversarial game |
| Density | Exact `p(x)` | Approximate (VAE) or none (GAN) |

**Simple training, slow generation:** every element needs one pass through the network. A 16 × 16 PixelCNN image needed 256 passes. Phone autocomplete and LLMs such as GPT and Claude work the same way.

## From RNNs to LSTM

![Simple RNN vs. LSTM](figures/ar-rnn-lstm.jpg)

A **recurrent neural network (RNN)** reads a sequence one element at a time, combining the current input with a hidden state (its memory) carried from the previous step. An **LSTM** has the same unrolled structure; what changes is the cell inside the box.

| | Simple RNN | LSTM (Hochreiter & Schmidhuber, 1997) |
|---|---|---|
| Cell | One `tanh` layer | Three gates and a cell state |
| Memory update | Rewritten every step | Updated by addition |
| Reach | Short memory | Hundreds of steps |

## Why does a simple RNN forget?

![The gradient shrinking as it flows back in time](figures/ar-vanishing.jpg)

In "Maria went to the market, … came back late and **she** was tired", predicting *she* depends on *Maria*, many steps earlier. The error at *she* produces a gradient that flows back in time (backpropagation through time). In a simple RNN the memory is rewritten at every step, so going backward the gradient is multiplied by one factor per step, usually smaller than 1.

| Steps back (factor 0.8 per step, illustrative) | Gradient left |
|---|---|
| 1 | 80% |
| 10 | 11% |
| 50 | 0.001% |
| 99 | ≈ 0 |

The signal shrinks exponentially, so the network only learns dependencies a few dozen steps long. The opposite problem, factors larger than 1, makes the gradient explode; that is handled with gradient clipping.

## Tokenization: by word or by character?

![Word vs. character tokenization](figures/ar-tokenization.jpg)

| | By word (used here) | By character |
|---|---|---|
| Vocabulary | Large (10,000 words) | Small (letters and symbols) |
| Sequence length | Short | Long (many more steps) |
| Rare words | Become `[UNK]` | Can always be written |
| Can invent words? | No | Yes |

## Generating recipes: the data

![Text → words → numbers → input and target](figures/ar-data.jpg)

- **Dataset:** Epicurious recipes (Kaggle `hugodarwood/epirecipes`): **20,111 recipes** with a title and directions.
- **Tokens:** lowercase text, punctuation split into its own tokens; vocabulary of the **10,000** most frequent words. Token 0 is padding/end, token 1 is `[UNK]` (in *Ham Persillade with Mustard*, the rare word *persillade* becomes `[UNK]`).
- **Sequences** of 200 tokens, padded or cut.
- **No labeling needed:** the target at each position is simply the next token. Each word's number is its rank in the frequency list.

## The LSTM cell: memory with gates

![The LSTM cell state and its three gates](figures/ar-lstm-cell.jpg)

| Gate | Role |
|---|---|
| 1 · Forget | Erases what is no longer useful from the memory |
| 2 · Input | Stores new information |
| 3 · Output | Decides what becomes the step's output |

Each gate looks at the current word and the previous output and produces a value between 0 (closed) and 1 (open). The gates are learned during training.

```text
f_t = σ(W_f · [h_{t−1}, x_t] + b_f)        forget gate
i_t = σ(W_i · [h_{t−1}, x_t] + b_i)        input gate
C̃_t = tanh(W_C · [h_{t−1}, x_t] + b_C)    candidate content
C_t = f_t ⊙ C_{t−1} + i_t ⊙ C̃_t          cell state (by addition)
o_t = σ(W_o · [h_{t−1}, x_t] + b_o)        output gate
h_t = o_t ⊙ tanh(C_t)                      step output
```

> **Memory is updated by addition, not rewritten.** The derivative of `C_t` with respect to `C_{t−1}` is essentially `f_t`, so when the forget gate stays close to 1 the gradient crosses many steps almost intact. The LSTM mitigates the vanishing gradient but does not eliminate it, which is one motivation for Transformers.

## Model architecture

![Embedding → LSTM → Dense + softmax](figures/ar-lstm-architecture.jpg)

| Layer | Output | Parameters |
|---|---|---|
| Embedding (each token → 100 numbers) | (batch, n, 100) | 10,000 × 100 = 1,000,000 |
| LSTM, 128 units | (batch, n, 128) | 4 × [(128 + 100) × 128 + 128] = 117,248 |
| Dense + softmax (one probability per word) | (batch, n, 10,000) | (128 + 1) × 10,000 = 1,290,000 |
| **Total** | | **2,407,248** |

The LSTM itself, the "brain" of the model, holds only about 5% of the parameters; most sit in the layers that connect the model to the vocabulary. Loss: sparse categorical cross-entropy; optimizer: Adam.

## Generated text during training

![Generated text and loss at epochs 1, 2 and 3](figures/ar-lstm-training.jpg)

The book trains for 25 epochs; the group ran 3 on a Mac (Apple M2 GPU, about 2.5 min per epoch). At the end of each epoch the model writes a recipe from the prompt `recipe for`:

| Epoch | Loss | What the text shows |
|---|---|---|
| 1 | 4.43 | Recipe vocabulary (*saucepan*, *whisk*, *325°f*), no grammar |
| 2 | 3.06 | A plausible title and short correct phrases (*season sauce with salt and pepper*) |
| 3 | 2.48 | The *title \| directions* structure is in place; combinations still make little sense |

The model never received grammar rules: everything comes from predicting the next token.

## Sampling and temperature

![Next-word probabilities at temperatures 1.0 and 0.2](figures/ar-temperature.jpg)

At each step the model outputs a probability distribution, not a word. **Temperature** reshapes it before sampling: each probability is raised to `1/T` and renormalized.

| Temperature | Effect | Example after `recipe for chocolate ice cream \|` |
|---|---|---|
| Low (0.2) | Predictable and repetitive | *preheat* goes from 18.4% to 92.7% |
| High (1.0) | More variety, more errors | Other plausible verbs keep their chance |

The `temperature` parameter of today's LLM APIs is exactly this mechanism.

## PixelCNN: images as a sequence of pixels

![Pixels generated row by row with a masked filter](figures/ar-pixelcnn-mask.jpg)

PixelCNN (van den Oord et al., 2016) applies the same idea to images: pixels are generated **row by row, left to right**, and each pixel may only look at pixels already generated. A convolution processes all pixels in parallel during training; a **mask** keeps any pixel from seeing the future.

| Mask | Where | What it hides |
|---|---|---|
| Type A | First layer | Future pixels **and the pixel itself** (otherwise it would copy the answer) |
| Type B | Later layers | Only future pixels; the center now holds information from the past only |

Like reading a book: line by line, left to right, without peeking ahead.

## PixelCNN architecture

![Input, masked layers, per-pixel output](figures/ar-pixelcnn-architecture.jpg)

| Item | Value |
|---|---|
| Data | Fashion-MNIST reduced to **16 × 16** pixels and **4 gray levels** |
| Layers | Masked convolutions (A 7×7, then B) plus residual blocks |
| Output | For each pixel, a probability for each of the 4 gray levels |
| Parameters | 307,460 |
| Training | 30 epochs (the book uses 150); about 45 min on the M2 GPU; Adam, lr 0.0005, batch 128 |
| Loss | Per-pixel cross-entropy, 0.494 → 0.343 |

Why 16 × 16 and 4 levels? Generation is pixel by pixel, so 16 × 16 means 256 passes (28 × 28 would be 784), and each gray level is a softmax class: with 256 classes the network would have to learn on its own that level 100 is close to 101. In short: **a 4-class classifier for each pixel that can only look backward.**

![Originals and samples at epochs 1 and 30](figures/ar-pixelcnn-samples.jpg)

After 30 epochs, shoes, T-shirts, trousers and bags are recognizable, with some noise. Some samples fall apart because one wrong pixel early on influences every pixel after it, a typical weakness of autoregressive models. Each image required **256 passes** through the network.

## From the LSTM to today's LLMs

![Timeline from LSTM to GPT and Claude](figures/ar-to-llms.jpg)

| Year | Model | Contribution |
|---|---|---|
| 1997 | LSTM | Memory with gates |
| 2014 | GRU | A lighter cell (2 gates, no separate cell state) |
| 2016 | PixelCNN | Masked convolutions |
| 2017 | PixelCNN++ | Output as a mixture of distributions over all 256 levels |
| 2017 | Transformer | Attention instead of recurrence |
| 2018+ | GPT, Claude… | LLMs: still autoregressive |

| What stayed the same | What the Transformer changed |
|---|---|
| Generates one token at a time | Attention: each position sees all previous tokens directly |
| Trains by predicting the next token | Parallel training, not step by step |
| Samples the output with temperature | Billions of parameters |

The autoregressive loop (*predict → sample → append → repeat*) is the same one behind today's LLMs; what changed is the architecture that computes the next-token distribution. The [Large Language Model](../../large-language-model/theory/01-understanding-llms.md) section builds one from scratch.
