# Ch. 7 · Energy-based models

Energy-based models (EBMs) borrow an idea from physics: the probability of a state can be written with a **Boltzmann distribution** of an energy function. A network learns to give **low energy to real data and high energy to everything else**, and new samples are found by walking downhill on that energy surface.

The page follows the group's slides (family 5) and chapter 7 of the book, with its notebook `07_ebm/01_ebm/ebm.ipynb`.

![How do we generate a digit from scratch?](figures/ebm-problem.jpg)

**The problem:** start from a grid of random pixels and end with a plausible handwritten digit. The model has no decoder and no generator network; all it has is a function that says how plausible an image is.

**Main topics**

- The problem: from noise to a digit, and the Long-au-Vin running club.
- The Boltzmann distribution and its intractable denominator.
- The energy function: a CNN with swish activations.
- Sampling with Langevin dynamics.
- Training with contrastive divergence and a sample buffer.
- Boltzmann machines, RBMs, and the bridge to diffusion models.

## The Long-au-Vin running club

The book's story: Diane Mixx, a coach in the fictional French town of Long-au-Vin, can estimate how much **energy** an athlete has left after a race just by looking at them. Lower energy is better, because elite athletes give everything.

- **Training herself:** she compares her readings of known elite athletes with the best runners of her club and keeps the **contrast** between the two groups as large as possible. That is *contrastive divergence*.
- **Creating champions:** she measures a runner, works out the best small adjustment, measures again and repeats. Step by step, the energy goes down until the runner is indistinguishable from an elite athlete. That is *Langevin dynamics*.

## The energy-based model

![A low-energy valley and a high-energy hill](figures/ebm-landscape.jpg)

An EBM models the data with a Boltzmann distribution, where `E_θ(x)` is the **energy** (or score) of an observation:

```text
p_θ(x) = exp(−E_θ(x)) / ∫ exp(−E_θ(x̂)) dx̂
```

A neural network is trained to output **low energy** for likely observations (`p` close to 1) and **high energy** for unlikely ones (`p` close to 0). This raises two problems:

| Problem | Why it is hard | The EBM's answer |
|---|---|---|
| Sampling | The network scores an image, but how do we *produce* a low-energy image? | **Langevin dynamics** |
| Training | The denominator integrates over every possible image, which is intractable, so plain maximum likelihood is impossible | **Contrastive divergence** |

Think of the energy as a landscape over the space of all images: real digits sit in the **valleys** (low energy, high probability) and noise sits on the **hills**. The partition function `Z` (the denominator) is what makes the landscape a proper probability distribution.

Normalizing flows go to great lengths to keep a valid density at every step. EBMs take the opposite route: they never compute the denominator at all.

## The energy function

![An MNIST image goes through a CNN and comes out as a single number](figures/ebm-energy-function.jpg)

The book uses MNIST digits, scaled to `[-1, 1]` and padded to 32 × 32. The energy function `E_θ(x)` is a small CNN that maps an image to a single number:

```python
ebm_input = layers.Input(shape=(32, 32, 1))
x = layers.Conv2D(16, kernel_size=5, strides=2, padding="same", activation=activations.swish)(ebm_input)
x = layers.Conv2D(32, kernel_size=3, strides=2, padding="same", activation=activations.swish)(x)
x = layers.Conv2D(64, kernel_size=3, strides=2, padding="same", activation=activations.swish)(x)
x = layers.Conv2D(64, kernel_size=3, strides=2, padding="same", activation=activations.swish)(x)
x = layers.Flatten()(x)
x = layers.Dense(64, activation=activations.swish)(x)
ebm_output = layers.Dense(1)(x)          # linear: any value in (−∞, ∞)
model = models.Model(ebm_input, ebm_output)
```

**Swish** (`swish(x) = x · sigmoid(x)`) looks like ReLU but is smooth. Smooth gradients matter here because sampling relies on the gradient of the energy with respect to the input.

## Sampling with Langevin dynamics

![A ball rolling downhill on the energy surface, with a little noise](figures/ebm-langevin.jpg)

Start from random noise and take small steps **against the gradient of the energy with respect to the input**, adding a little noise at each step so the walk does not get stuck in a local minimum (stochastic gradient Langevin dynamics):

```text
x_k = x_{k−1} − η · ∇_x E_θ(x_{k−1}) + ω       with ω ~ N(0, σ)  and  x_0 ~ U(−1, 1)
```

`η` is the step size: too large and the steps jump over minima, too small and convergence is slow.

| | Training a network | Langevin dynamics |
|---|---|---|
| What is fixed | The input data | The network weights |
| Gradient with respect to | The **weights** | The **input image** |
| What goes down | The loss | The energy of the image |

It is the same idea, gradient descent, applied to a different function and a different variable. For MNIST the walk happens in a 1,024-dimensional space (32 × 32 pixels).

```python
def generate_samples(model, inp_imgs, steps, step_size, noise):
    for _ in range(steps):
        inp_imgs += tf.random.normal(inp_imgs.shape, mean=0, stddev=noise)  # a little noise
        inp_imgs = tf.clip_by_value(inp_imgs, -1.0, 1.0)
        with tf.GradientTape() as tape:
            tape.watch(inp_imgs)
            out_score = -model(inp_imgs)                     # energy score
        grads = tape.gradient(out_score, inp_imgs)           # gradient w.r.t. the input
        grads = tf.clip_by_value(grads, -0.03, 0.03)
        inp_imgs += -step_size * grads                       # step downhill
        inp_imgs = tf.clip_by_value(inp_imgs, -1.0, 1.0)
    return inp_imgs
```

## Training with contrastive divergence

![Real digits push the energy down; generated samples push it up](figures/ebm-contrastive.jpg)

The goal is still to minimize the negative log-likelihood. For a Boltzmann distribution its gradient splits into two expectations (Hinton, 2002):

```text
∇_θ L = E_{x ~ data}[ ∇_θ E_θ(x) ] − E_{x ~ model}[ ∇_θ E_θ(x) ]
```

In words: **push the energy of real images down and the energy of generated images up**, as far apart as possible. The loss becomes the difference between the scores of fake and real samples, with no normalization needed.

```mermaid
flowchart LR
  R["Real images<br/>(+ tiny noise)"] --> E["Energy network E_θ"]
  B["Buffer of past samples<br/>+ 5% fresh noise"] --> LG["Langevin sampler<br/>60 steps"] --> F["Fake images"] --> E
  E --> L["loss = mean(score_fake) − mean(score_real)<br/>+ α · mean(score_real² + score_fake²)"]
  F -->|"stored back"| B
```

![Buffer plus fresh noise make the negative batch](figures/ebm-buffer.jpg)

Fake samples come from the Langevin sampler. A perfect sample would need infinitely many steps, so each training step runs only a few (60) and relies on a **buffer**:

- The buffer starts as 128 random-noise images.
- Each batch takes about **5%** fresh noise and **95%** from the buffer, so chains keep improving across iterations.
- The new samples go back into the buffer, capped at 8,192 images.

The training step adds a little noise to the real images to avoid overfitting, and a **regularization** term (`α = 0.1`) keeps the scores from growing without bound. The book trains with Adam (lr 0.0001) for 60 epochs.

## Analysis

![From noise to a digit: Langevin snapshots and samples after 50 epochs](figures/ebm-results.jpg)

- The **training loss stays roughly constant**. The model improves, but so do the buffer samples it is compared against.
- The book therefore tracks a **validation contrastive divergence**: scores of pure random noise versus real images. It falls over the epochs as the model separates noise from digits better.
- **Generation:** run the Langevin sampler from pure noise for many steps (the book uses 1,000), and plausible digits emerge as the image slides downhill. The snapshots at steps 0, 1, 3, 5, 10, 30, 50, 100, 300 and 999 show a **6** forming out of the noise: the rough stroke appears within the first 5–10 steps and the rest of the walk sharpens it.
- **Samples after 50 epochs** of training are recognizable digits of several classes (4, 1, 6, 9, 3, 8, 0), with some ragged strokes.

## Other energy-based models

| Model | Idea | Limitation |
|---|---|---|
| **Boltzmann machine** (Ackley et al., 1985) | Fully connected, undirected network of binary visible and hidden units, with energy `E(v, h) = −½ (vᵀLv + hᵀJh + vᵀWh)`; trained by contrastive divergence with **Gibbs sampling** | Very slow; does not scale |
| **Restricted Boltzmann machine (RBM)** | Removes connections within the same layer, giving a bipartite graph; RBMs can be stacked into deep belief networks | Still needs Gibbs sampling with long mixing times |
| **Deep EBM** (Du & Mordatch, 2019) | A CNN energy function with Langevin sampling: the approach of this chapter | Sampling is expensive |

Langevin dynamics later evolved into **score matching**, which directly estimates the gradient of the log density. That line of work led to **denoising diffusion models** ([Ch. 8](08-diffusion-models.md)), which power models such as DALL·E 2 and Imagen.

## Summary

![Training shapes the landscape; generation moves the ball](figures/ebm-summary.jpg)

| Stage | What changes | What stays fixed | Gradient with respect to |
|---|---|---|---|
| **Train** | The network reshapes the landscape: valleys under real digits, hills under samples | The images | The weights `θ` |
| **Generate** | The ball (the image) rolls downhill | The landscape (the network) | The pixels `x` |

- An EBM is a network trained to give low energy to real data and high energy to generated data.
- The normalizing denominator is intractable, so EBMs use two tricks: **contrastive divergence** to train and **Langevin dynamics** to sample.
- Contrastive divergence is equivalent to minimizing the negative log-likelihood, without ever computing the denominator.
