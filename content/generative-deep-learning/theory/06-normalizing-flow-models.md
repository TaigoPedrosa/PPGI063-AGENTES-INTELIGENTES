# Ch. 6 · Normalizing flow models

Normalizing flows transform images into simple Gaussian noise with layers that are **fully invertible**, so the same network can be run backward to turn new noise into new images and to compute the exact density of any data point.

**Main topics**

- Jacob and the F.L.O.W. machine: the intuition.
- Where flows sit among the generative families.
- The change of variables and the Jacobian determinant (the "stretch factor").
- RealNVP: coupling layers, masks and the two-moons example.
- GLOW (invertible 1×1 convolutions) and FFJORD (continuous-time flows).

## Jacob and the F.L.O.W. machine

The book's story: Jacob owns a silver box called **F.L.O.W.** (*Finding Likenesses Of Watercolors*).

```mermaid
flowchart LR
  A["🎨 Watercolor"] -->|"1 · forward: normalize"| M["⚙️ F.L.O.W.<br/>fully reversible"]
  M --> N["🔔 Grid of Gaussian noise"]
  N -. "2 · backward: the exact original returns" .-> M
  B["🔔 Ring the bell:<br/>new random numbers"] -. "3 · backward: a new painting" .-> M
```

1. **Normalize:** a painting goes in the front and comes out as an orderly grid of random numbers (a standard Gaussian).
2. **Exact inversion:** feeding those numbers into the back undoes every step, and the original returns with no blur.
3. **Generate:** ringing the bell produces fresh Gaussian numbers, and running them backward produces a new painting in the same style.

**Golden rule:** in a normalizing flow, the input image and the noise grid have **exactly the same size**. No information is discarded.

## Flows among the generative families

| Family | How it works | Reconstruction | Generation |
|---|---|---|---|
| VAE | Compresses to a smaller summary; slightly blurry outputs | Approximate | Fast |
| GAN | Generator vs. detective; sharp but hard to train | Cannot reconstruct | Fast |
| Autoregressive | One pixel or word at a time | No latent map | Slow |
| **Normalizing flow** | **Stretches and folds** pixel space with invertible layers | **Exact** | **Fast** |

## The change of variables: a rubber sheet

Imagine painting a watercolor on an elastic sheet. Squeezing a 3 × 2 rectangle into a 1 × 1 square concentrates the ink; stretching it thins the ink out. **The total amount of ink never changes.** Probability behaves the same way: it must still integrate to 1 after the transformation.

If `z = f(x)` is invertible, the density of `x` is the density of `z` times how much `f` stretches or squeezes space around `x`:

```text
p_X(x) = p_Z(f(x)) · | det( ∂z / ∂x ) |
```

The term `|det J|` is the absolute value of the **Jacobian determinant**, the local "stretch factor". In the 3 × 2 → 1 × 1 example the area shrinks by 6, so the density is 6 times higher.

Two requirements make this usable in a network:

1. `f` must be **invertible**, so we can go from data to noise and back.
2. `det J` must be **cheap to compute**. For a general D × D Jacobian it costs O(D³), which is impossible for images.

Training then simply maximizes the exact log-likelihood:

```text
log p_X(x) = log p_Z(f(x)) + log |det J|
```

## RealNVP: coupling layers

RealNVP (Dinh et al., 2017) meets both requirements with **coupling layers**. In each layer, half of the dimensions are **frozen** 🔒 and passed through unchanged; they are used as a guide to **scale and shift** the other half 🎨:

```text
x = [x_a, x_b]             (split by a mask)
y_a = x_a                   frozen half
y_b = x_b ⊙ exp(s(x_a)) + t(x_a)
```

- **Invertible:** `x_b = (y_b − t(y_a)) ⊙ exp(−s(y_a))`. The networks `s` and `t` never need to be inverted, so they can be any network.
- **Cheap Jacobian:** the Jacobian is lower triangular, so its determinant is just the product of the diagonal: `log |det J| = Σ s(x_a)`.
- **Alternating masks:** the next layer swaps which half is frozen, so every dimension gets transformed.

```mermaid
flowchart LR
  X["x (data)"] --> L1["Coupling 1<br/>🔒 half A · 🎨 half B"] --> L2["Coupling 2<br/>🎨 half A · 🔒 half B"] --> L3["…"] --> Z["z ~ N(0, I)"]
  Z -. "inverse: generation" .-> X
```

For images, the masks follow a checkerboard or split the channels, and `s` and `t` are convolutional networks.

## The two-moons example

The book's notebook (`06_normflow/01_realnvp/realnvp.ipynb`) trains RealNVP on a 2D dataset:

| Item | Value |
|---|---|
| Data | `make_moons(3000, noise=0.05)`, normalized |
| Target distribution | Standard 2D Gaussian |
| Model | 6 coupling layers with alternating masks; `s` and `t` are dense networks of 256 units, L2 regularization 0.01 |
| Training | Adam, lr 0.0001, batch 256, 300 epochs; loss = negative log-likelihood |

```python
model = RealNVP(input_dim=2, coupling_layers=6, coupling_dim=256, regularization=0.01)
model.compile(optimizer=optimizers.Adam(learning_rate=0.0001))
model.fit(normalized_data, batch_size=256, epochs=300)
```

After training, the forward pass `f(x)` unfolds the two moons into a round Gaussian cloud, and the inverse pass `g(z)` folds points sampled from the cloud back into two new moons.

## GLOW and FFJORD

| Model | Idea | What it enabled |
|---|---|---|
| **GLOW** (Kingma & Dhariwal, NeurIPS 2018) | Replaces the fixed swap of channels between layers with a **learnable invertible 1×1 convolution**, a channel mixer that is fully reversible | Realistic high-resolution faces and smooth latent manipulations |
| **FFJORD** (Grathwohl et al., ICLR 2019) | A **continuous-time** flow: instead of discrete layers, the transformation is an ordinary differential equation `dz/dt = f_θ(z(t), t)` solved by an ODE solver from `t0` (Gaussian) to `t1` (data) | Free-form transformations without the coupling-layer restrictions |

In summary, normalizing flows produce good samples **and** give an exact, tractable data density, at the cost of a constrained, invertible architecture.

> **In the demo:** the [normalizing flows seminar](../demos/normalizing-flows.md) animates the F.L.O.W. machine, the rubber sheet, an 8×8 coupling-layer grid, the two moons, GLOW's channel mixer and FFJORD's continuous flow.
