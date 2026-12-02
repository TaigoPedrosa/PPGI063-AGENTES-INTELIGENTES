# VAE latent space lab

An interactive lab built by the group for the presentation of [Ch. 3 · Variational autoencoders](../theory/03-variational-autoencoders.md): the "infinite wardrobe" with six Fashion-MNIST classes in a 2D latent space, and a decoder that "sews" a 64 × 64 garment for any point you hover over.

The interface is in Portuguese.

<iframe src="content/generative-deep-learning/demos/vae-lab.html" title="VAE latent space lab" loading="lazy" style="width:100%;height:1150px;border:1px solid var(--hair-2);border-radius:var(--radius-sm);background:var(--bg-2);"></iframe>

<p><a href="content/generative-deep-learning/demos/vae-lab.html" target="_blank" rel="noopener">Open the lab in a new tab</a> (recommended for full screen).</p>

## What to try

| Control | What it shows |
|---|---|
| **AE Padrão / VAE** | The same six classes as a plain autoencoder (scattered clusters, uneven sizes, empty holes) and as a VAE (Gaussian clouds packed inside `N(0, I)`) |
| **β slider** (*Cabo de Guerra*) | The tug of war: β = 0 behaves like an autoencoder, β ≈ 1 is the balanced VAE, β = 3.5 collapses every cloud onto the origin and the garments turn into a grey blur (posterior collapse) |
| Hover / click on the map | The decoder output for that point; a click pins the point. In AE mode, the empty center produces broken, checkerboard-like images |
| **Sortear Amostra** | The reparameterization trick, `z = μ + σ ⊙ ε`, drawn as two arrows: origin → `μ` and `μ` → `z` |
| **Morphing A → B** | Six interpolation steps between two draggable pins (trousers → dress, boot → sneaker, T-shirt → bag). In AE mode the middle steps fall into holes; in VAE mode the transition is smooth |
| Live telemetry | Reconstruction loss, KL divergence and a continuity score moving with β |

> **Note:** this is a teaching simulation, not a trained network. The latent positions and the "decoded" garments are drawn procedurally to reproduce the behavior described in the book; the telemetry numbers are illustrative.
