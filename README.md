# Graph → Equation

A single self-contained web page that turns a **chart image** (or pasted points) into **ranked
mathematical equations**. It digitizes the curve pixels out of an image, then fits many models and
ranks them by accuracy.

**Live tool:** https://test20240324.github.io/curve-to-equation/

## How it works

1. **Digitize** — load a chart image; the page auto-detects the plot box and extracts each curve
   (by colour hue for multi-colour charts, or by run-tracking for solid monochrome curves).
2. **Calibrate** — type the four axis reference numbers so pixels become real `(x, y)` values.
3. **Fit** — every eligible model (logarithmic, power, exponential, logistic, Gaussian, log-normal
   peak, polynomials deg 1–4, …) is fit and ranked by R² with a parsimony tiebreak.

## 100% in-browser, nothing leaves your machine

- No server, no API, no API key, no login. All math runs locally in JavaScript.
- Works offline — you can also just download `index.html` and open it by double-click.
- Treat results as an engineering draft for human review; accuracy is bounded by digitization, and
  equations are valid only over the digitized x-range (never extrapolate).

## Privacy

The image you load never leaves the browser tab. Hosting on GitHub Pages only serves the static
page; it does not receive or store anything you upload into the tool.
