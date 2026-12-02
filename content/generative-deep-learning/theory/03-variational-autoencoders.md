# Ch. 3 · Variational autoencoders

From the plain autoencoder, which compresses well but generates badly, to the variational autoencoder (VAE), which organizes its latent space so that any point can be decoded into a valid image.

**Main topics**

- The "infinite wardrobe": encoder, latent space and decoder.
- The three failures of a plain autoencoder as a generator.
- Clouds instead of points, the reparameterization trick, and the KL divergence.
- The tug of war between reconstruction and KL (β).
- Generating faces on CelebA: latent arithmetic and morphing.
- The VAE's limitation (blur) and the step to GANs.

## The infinite wardrobe

The book's story: a wardrobe that stores each piece of clothing as just **two coordinates**. To make a new piece, pick an empty spot in the wardrobe and let the tailor (the decoder) sew whatever belongs there.

![The infinite wardrobe: encoder, latent space, decoder](figures/vae-wardrobe.jpg)

| Piece | Role |
|---|---|
| Encoder | Compresses an image (Fashion-MNIST, 32 × 32 = 1,024 pixels) into a point in a 2D latent space |
| Latent space | Groups similar items close together |
| Decoder | Turns any point of the latent space back into an image |

Nearby coordinates produce coherent variations, without storing any photos.

## The three failures of a plain autoencoder

A plain autoencoder is trained only to **reconstruct** its input. On Fashion-MNIST its 2D map does group items by type, but it fails as a generator:

![The three failures of a plain autoencoder](figures/vae-ae-failures.jpg)

| Failure | What happens |
|---|---|
| Uneven territories | Some classes (bags) take up huge areas, others are squeezed into a corner, so random sampling is biased |
| No boundaries | The map is not centered or bounded, so it is unclear where to sample from |
| Empty holes | There are gaps between clusters; a point like `[-1.1, -1.1]` decodes to a deformed image |

## How the VAE organizes the map

![Clouds, reparameterization and KL divergence](figures/vae-kl.jpg)

**1 · A cloud instead of a point.** The encoder outputs a mean `μ` and a log-variance `log σ²` for each latent dimension. Each image is mapped to a small Gaussian cloud, not a single point, so the neighborhood around it must also decode to something similar. That forces the space to be continuous.

**2 · The reparameterization trick.** Sampling is not differentiable, so the randomness is moved outside the network:

```text
z = μ + σ · ε        with ε ~ N(0, I)  and  σ = exp(0.5 · log σ²)
```

Gradients can now flow through `μ` and `σ` while `ε` is just an external input.

**3 · The KL divergence.** A second loss term pulls every cloud toward the standard normal `N(0, I)` centered at the origin:

```text
D_KL = -0.5 · Σ (1 + log σ² − μ² − σ²)
```

This fixes all three failures at once: the map becomes centered, bounded and without holes, so sampling `z ~ N(0, I)` lands somewhere meaningful.

**The tug of war (β).** The total loss balances the two forces:

```text
loss = reconstruction_loss + β · D_KL
```

| β | Effect |
|---|---|
| Too low | Behaves like a plain autoencoder: sharp reconstructions, holes in the map |
| Balanced | Continuous map and good reconstructions |
| Too high | All clouds collapse onto the origin (posterior collapse): blurry, generic images |

In the book's code the weight is applied the other way around: the reconstruction term is multiplied by **500** and the KL term is left at 1. Only the ratio between the two terms matters.

## Generating faces on CelebA

![Faces on CelebA: 200D latent space, latent arithmetic, morphing](figures/vae-celeba.jpg)

For faces, the book trains a VAE on **CelebA** (about 200,000 celebrity faces, in color) with a **200-dimensional** latent space, since faces are far more complex than clothing.

- **Generation:** sample `z ~ N(0, I)` and decode it, and an unseen face appears.
- **Latent arithmetic:** the "smile vector" is the average `z` of smiling faces minus the average `z` of non-smiling faces. Adding it to a serious face makes it smile.
- **Morphing:** walking in a straight line from face A to face B, `z = (1 − α)·z_A + α·z_B`, produces a smooth transition. That smoothness shows the map has no holes.

## Limitation and next step

![VAE limitation and the step to GANs](figures/vae-limitation.jpg)

| | VAE (Ch. 3) | GAN (Ch. 4) |
|---|---|---|
| Strength | Continuous latent map, ideal for editing and morphing | Sharp textures, high visual realism |
| How it judges quality | Pixel-by-pixel reconstruction loss | A discriminator network |
| Weakness | Blurry edges, because averaging pixels hedges between options | Harder to train |

> **In the demo:** the [VAE latent space lab](../demos/vae-lab.md) lets you switch between a plain autoencoder and a VAE, drag the β slider through the tug of war, sample with the reparameterization trick, and morph between two items.
