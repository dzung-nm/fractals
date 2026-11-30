# Fractals

A cross-platform Flutter application for exploring Mandelbrot and Julia sets. The app renders fractals in real time, supports zooming and pan-like navigation, provides several color palettes, and can export the current view as a PNG image.

This repository contains:

- `apps/fractals`: the Flutter desktop, mobile, and web application
- `packages/fractals_gen`: the Dart fractal-generation library

## Features

- Mandelbrot and Julia set rendering
- Interactive zoom with pinch gestures and mouse-wheel input
- Adjustable maximum iteration counts
- Configurable Julia set real and imaginary components
- Inferno, Ocean, and Aurora color palettes
- Optional performance HUD
- PNG image export
- Parallel rendering on native platforms using isolates

The web version does not support parallel rendering, so it may be slower than
the other versions that use isolates.

## Examples

### Mandelbrot

![Mandelbrot set](assets/mandelbrot.png)

![Mandelbrot set in HD](assets/mandelbrot_hd.png)

### Julia

![Julia set](assets/julia.png)

![Julia set in HD](assets/julia_hd.png)

## GitHub Pages

The web app is deployed automatically to GitHub Pages after **Source CI**
completes successfully for `main`.

- Live app: https://dzung-nm.github.io/fractals/
- Workflow: `.github/workflows/deploy-web.yml`

The repository must use **GitHub Actions** as its Pages build source under
**Settings > Pages**.
