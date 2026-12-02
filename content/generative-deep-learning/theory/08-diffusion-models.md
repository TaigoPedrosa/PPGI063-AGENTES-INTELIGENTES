# Ch. 8 · Diffusion models

Diffusion models learn to turn pure noise into an image by **removing a little noise at a time**. They are the family behind today's state-of-the-art image generators. The chapter follows the book's notebook `08_diffusion/01_ddm/ddm.ipynb`, which generates flowers.

**Main topics**

- The core idea: from noise to image, and the DiffuseTV analogy.
- The forward process and the one-step reparameterization.
- Diffusion schedules: linear, cosine and offset cosine.
- The U-Net that predicts the noise.
- Training: noise prediction, mean absolute error, AdamW and the EMA network.
- Sampling: the reverse process with DDIM.

## The core idea: from noise to image

![From a flower to static and back](figures/diff-idea.jpg)

| Piece | Meaning |
|---|---|
| Physical inspiration | Thermodynamic diffusion and score-based models; the breakthrough was DDPM (Ho et al., 2020) |
| Forward process | Gradually corrupts an image until it is pure static |
| Reverse process | A neural network removes noise in short steps |
| DiffuseTV analogy | Many small refinements beat one giant leap |

![The reverse process tries to undo the forward process](figures/diff-reverse.jpg)

The forward process `q(x_t | x_{t−1})` is fixed and needs no learning. Only the reverse process `p_θ(x_{t−1} | x_t)` is learned.

## The forward process and the reparameterization

![The forward noising step](figures/diff-forward.jpg)

Each forward step shrinks the image slightly and adds a little Gaussian noise, controlled by `β_t`:

```text
x_t = √(1 − β_t) · x_{t−1} + √β_t · ε_{t−1}        ε ~ N(0, I)
```

Iterating this `t` times is not necessary. With `α_t = 1 − β_t` and `ᾱ_t = α_1 · α_2 · … · α_t`, we can **jump straight from `x_0` to `x_t` in one step**:

```text
x_t = √ᾱ_t · x_0 + √(1 − ᾱ_t) · ε
```

| Term | Meaning |
|---|---|
| `ᾱ_t` (signal rate²) | The fraction of the original image's variance that remains |
| `1 − ᾱ_t` (noise rate²) | The fraction of noise; the two always sum to 1, so mean 0 and variance 1 are preserved at every `t` |

## Diffusion schedules

The **schedule** decides how fast the signal fades as `t` goes from 0 to `T`.

![Signal and noise under the linear, cosine and offset cosine schedules](figures/diff-schedules.jpg)

![An image corrupted by the linear (top) and cosine (bottom) schedules](figures/diff-schedules-images.jpg)

| Schedule | Behavior |
|---|---|
| Linear (DDPM) | `β_t` grows linearly; the image becomes almost pure noise long before the end, so many steps are wasted |
| Cosine | The signal falls more gently and is spread over the whole process |
| Offset cosine (used in the notebook) | A cosine with the signal rate kept between 0.95 and 0.02: it avoids tiny steps at the start and keeps some useful signal until the end |

```python
def offset_cosine_diffusion_schedule(diffusion_times):
    min_signal_rate = 0.02
    max_signal_rate = 0.95
    start_angle = tf.acos(max_signal_rate)
    end_angle = tf.acos(min_signal_rate)
    diffusion_angles = start_angle + diffusion_times * (end_angle - start_angle)
    signal_rates = tf.cos(diffusion_angles)
    noise_rates = tf.sin(diffusion_angles)
    return noise_rates, signal_rates
```

## The U-Net that predicts the noise

![The U-Net architecture](figures/diff-unet.jpg)

The network receives a **noisy image** (64 × 64 × 3) and its **noise variance**, and outputs the **predicted noise** with the same shape as the image.

| Piece | Role |
|---|---|
| Sinusoidal embedding | Encodes the noise variance (a single number) as a 32-dimensional vector, the same idea as positional encodings in Transformers; it is upsampled to 64 × 64 and concatenated to the image features |
| DownBlocks | Residual blocks + average pooling: halve the resolution and increase the channels (64 → 32 → 16 → 8) |
| Residual blocks | Process the 8 × 8 bottleneck |
| UpBlocks | Upsample back to 64 × 64 and concatenate the **skip connections** from the matching DownBlock |
| Final `Conv2D` | Produces the 3-channel noise estimate |

Skip connections let fine detail bypass the bottleneck, which is essential when the output must match the input pixel by pixel.

## Training

The dataset is the **Oxford 102 Flowers** set: a little over 8,000 color flower images, resized to 64 × 64.

```mermaid
flowchart LR
  X0["Real image x_0"] --> MIX["x_t = signal · x_0 + noise · ε"]
  T["Random diffusion time t"] --> MIX
  E["Noise ε ~ N(0, I)"] --> MIX
  MIX --> U["U-Net"] --> P["Predicted noise ε̂"]
  P --> L["loss = mean |ε − ε̂|"]
  E --> L
```

| Item | Value |
|---|---|
| Target | The Gaussian noise that was added (not the clean image) |
| Loss | Mean absolute error |
| Optimizer | AdamW (Adam with weight decay), lr 1e-3, weight decay 1e-4 |
| Epochs | 50 |
| EMA network | A second copy of the weights, `ema = 0.999 · ema + 0.001 · weights`, updated after each step and used for generation because it is more stable |

![Prediction of the noise, loss and EMA](figures/diff-sampling-step.jpg)

## Sampling: the reverse process

Generation starts from pure noise and repeats one step:

1. **Predict the noise** `ε_t` in `x_t` and use it to estimate the clean image `x_0`.
2. **Re-apply the predicted noise**, but only up to time `t − 1`, to get `x_{t−1}`.

```text
x_{t−1} = √ᾱ_{t−1} · x̂_0  +  √(1 − ᾱ_{t−1} − σ_t²) · ε̂_t  +  σ_t · ε_t
          (predicted x_0)    (direction pointing to x_t)     (random noise)
```

With `σ_t = 0` for every step this is a **DDIM** (Denoising Diffusion Implicit Model, Song et al., 2020): generation becomes **deterministic**, so the same initial noise always gives the same image, which gives a well-defined mapping from latent noise to pixels.

The number of sampling steps does not need to match the training process (on the order of 1,000 steps). More steps give sharper images but take linearly longer. One giant leap only produces a hazy blob, and there is little gain between 20 and 100 steps, so the book uses **20**. Because the mapping is deterministic, it is also possible to interpolate between two noise tensors (with spherical interpolation) and get a smooth transition between generated flowers.

## Connection with the other families

- Like an **EBM**, a diffusion model learns the gradient of the data's log density (the *score*): predicting the noise is equivalent to estimating it.
- Like a **VAE**, it can be read as a sequence of encoders (fixed) and decoders (learned), with a latent space the same size as the image.
- Unlike a **GAN**, training is a simple, stable regression, which is a big part of why diffusion took over image generation.

> **In the demo:** the [diffusion models lab](../demos/diffusion-lab.md) animates the forward process under the three schedules, steps through DDIM and DDPM sampling, lets you inspect the U-Net and the sinusoidal embedding, and shows the loss curve of the group's 200-epoch training run.
