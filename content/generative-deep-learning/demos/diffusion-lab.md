# Diffusion models lab

An interactive lab built by the group for [Ch. 8 · Diffusion models](../theory/08-diffusion-models.md), based on the book's notebook `ddm.ipynb` (Oxford 102 Flowers, 64 × 64). Four tabs cover the forward process, DDIM sampling, the U-Net and the group's own training run.

The interface is in Portuguese.

<iframe src="content/generative-deep-learning/demos/diffusion-lab.html" title="Diffusion models lab" loading="lazy" style="width:100%;height:1150px;border:1px solid var(--hair-2);border-radius:var(--radius-sm);background:var(--bg-2);"></iframe>

<p><a href="content/generative-deep-learning/demos/diffusion-lab.html" target="_blank" rel="noopener">Open the lab in a new tab</a> (recommended for full screen).</p>

## The four tabs

| # | Tab | What to try |
|---|---|---|
| 1 | Forward process & schedules | Pick a flower, a schedule (offset cosine, cosine, linear) and a time `t/T`; watch `x_t = √ᾱ_t · x_0 + √(1 − ᾱ_t) · ε` computed pixel by pixel, the signal/noise "volume mixer" that always sums to 100%, and the three schedules plotted side by side |
| 2 | Reverse process & DDIM | Generate a flower from pure noise in 1–100 steps; inspect each iteration's input `x_t`, predicted noise `ε̂`, estimated clean image `x̂_0` and next image `x_{t−1}`; switch between deterministic DDIM (`σ_t = 0`) and stochastic DDPM (`σ_t > 0`) |
| 3 | U-Net & sinusoidal embedding | Click each block of the U-Net (DownBlocks 32/64/96, the 8 × 8 × 128 bottleneck, UpBlocks, skip connections) to see tensor shapes and the Keras code; drag the noise variance to see its 32-dimensional embedding as a heatmap and bar chart |
| 4 | Interpolation & training | Interpolate between two noise seeds spherically (variance stays 1) or linearly (variance drops to 0.5 and the image fades); scrub through the loss curve of the group's training run |

## The group's training run

The book trains for 50 epochs. The group trained for **200 epochs** (batch 64, 127 steps per epoch) on a local GPU, replacing `ddm.fit()` with a custom Python loop that keeps the same model, schedule, loss and `train_step`. That brought one step from about 15 s to 0.236 s, roughly 30 s per epoch. The noise loss (MAE) fell from 0.3187 in epoch 1 to about 0.172 by epoch 200, with most of the drop in the first 5 epochs.

> **Note:** the flowers are drawn procedurally and the denoising is simulated in the browser; no model runs in the page. The schedules, the reparameterization formula and the sinusoidal embedding are computed exactly, and the loss curve uses the values recorded in the group's run.
