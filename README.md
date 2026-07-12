# CSS Neon Rings

A glowing 3D ring animation created entirely with **HTML and CSS**.

The project uses layered circles, CSS custom properties, staggered animation delays, 3D transforms, shadows, and hue rotation to create a flowing neon portal effect.

## Live Demo

[View CSS Neon Rings on Vercel](https://css-neon-rings.vercel.app/)

## Features

- Pure HTML and CSS
- No JavaScript
- Responsive sizing with `vmin`
- Staggered animation timing
- 3D perspective using CSS transforms
- Animated color cycling
- Neon glow effects with `box-shadow`

## Built With

- HTML5
- CSS3
- Vercel

## How It Works

Each ring receives a custom `--i` value that controls its size and animation delay.

```css
width: calc(var(--i) * 2.5vmin);
animation: animate 3s ease-in-out calc(var(--i) * 0.08s) infinite;
```

The rings are tilted using `rotateX()`, moved vertically with `translateY()`, and recolored through `hue-rotate()`.

## Run Locally

1. Clone the repository:

```bash
git clone <your-repository-url>
```

2. Open the project folder.

3. Open `index.html` in your browser.

No installation or build process is required.

## Project Purpose

This project was created as a small CSS animation experiment focused on motion, depth, timing, and visual effects.

## Author

Created by Lazar Majstorovic.
