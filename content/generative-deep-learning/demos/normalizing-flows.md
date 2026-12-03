# Normalizing flows seminar

An interactive seminar built by the group for [Ch. 6 · Normalizing flow models](../theory/06-normalizing-flow-models.md): five slides with animations of RealNVP, GLOW and FFJORD. Use the tabs or the ← and → keys to navigate.

The interface is in Portuguese.

<iframe src="content/generative-deep-learning/demos/normalizing-flows.html" title="Normalizing flows seminar" loading="lazy" style="width:100%;height:900px;border:1px solid var(--hair-2);border-radius:var(--radius-sm);background:var(--bg-2);"></iframe>

<p><a href="content/generative-deep-learning/demos/normalizing-flows.html" target="_blank" rel="noopener">Open the seminar in a new tab</a> (recommended for full screen).</p>

## The five slides

| # | Slide | What to try |
|---|---|---|
| 1 | F.L.O.W. machine | *Digitalizar* (painting → noise), *Recuperar Original* (exact inversion), *Tocar o Sino* (new noise → new painting), plus a comparison table of the generative families |
| 2 | Rubber sheet | Stretch, squeeze and skew a 3 × 2 watercolor: the ink gets more concentrated or more diluted, but the total stays 100%, which is the intuition behind the Jacobian determinant |
| 3 | RealNVP & pixels | Step an 8 × 8 face through four coupling layers with alternating 🔒/🎨 masks and back; then animate the two moons unfolding into a Gaussian over 6 layers and sample new moons from it |
| 4 | Notebook `realnvp.ipynb` | Code cells from the book's notebook with simulated outputs: data, coupling layer, training curve and the 2 × 2 panel *X → f(X)* and *Z → g(Z)*, before and after training |
| 5 | GLOW & FFJORD | Mix and unmix RGB channels with an invertible 1×1 convolution; watch particles flow continuously from a Gaussian (`t = 0`) to three modes (`t = 1`) |

> **Note:** the animations and the notebook outputs on slide 4 are simulated in the browser; no model runs in the page. The cells are a simplified version of the book's code. The book's notebook uses 3,000 points and 6 coupling layers (see [Ch. 6](../theory/06-normalizing-flow-models.md)).
