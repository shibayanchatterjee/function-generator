# Equation Curve Plotter

A single-file web app that plots curves for linear and nonlinear equations.

## Run it

Open `index.html` in any modern browser. No build step and no dependencies
(it loads web fonts from Google Fonts when online; it works offline with fallback fonts).

## Features

- **2D curves**: type equations such as `y = 2x + 1` or `y = sin(x) * x^2`. Zoom and pan,
  root and y-intercept readout. Extra letters (e.g. `a`, `b`) become parameter sliders.
- **3D surfaces**: plot `z = f(x, y)` with a custom canvas renderer. Drag to rotate, optional auto-rotate.
- **3D shapes**: add spheres, cubes, cylinders, cones and tori with position, size and colour,
  drawn in the same scene as the surfaces.
- Its own safe expression parser (no `eval`). State is saved in the browser's localStorage.

## Files

- `index.html` is the whole app (HTML, CSS and JavaScript).
- `versions/` keeps earlier versions: v1 (2D only) and v2 (2D plus 3D surfaces).
