# Grid 2x2 / 3x3

A lightweight web app for creating custom photo collages in a 2x2 or 3x3 grid, with live styling controls and instant export to image.

## Description

This project is a small front-end app built with HTML, CSS, and JavaScript. It allows users to:

- upload up to 9 photos;
- automatically generate a 2x2 layout for up to 4 images or a 3x3 layout for 5 to 9 images;
- rearrange photos with drag and drop;
- customize borders, spacing, colors, rounded corners, and shadows;
- preview the result in real time;
- export the final composition as a PNG image;
- share the image directly via the browser when supported.

## Live Demo

The project is available here:

- https://grid-2x2-3x3.vercel.app

## Features

- Multiple image upload
- Dynamic 2x2 / 3x3 grid layout
- Drag-and-drop photo reordering
- Styling controls for:
  - outer border
  - inner gap
  - background/border color
  - rounded corners
  - external and internal shadows
- Live preview
- PNG export
- Native browser sharing support

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Tailwind CSS (via CDN)
- html-to-image

## Getting Started

### Option 1: Open directly in the browser

1. Clone or download the repository.
2. Open `index.html` in your browser.

### Option 2: Run a local server

You can also serve the project locally with a simple static server:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Project Structure

```text
.
├── index.html
├── README.md
└── assets/ (optional future additions)
```

## How to Use

1. Upload your photos.
2. Adjust the layout and styling as needed.
3. Change the border, gap, shadow, and rounded-corner options.
4. Preview the result live.
5. Download or share the final image.

## Notes

This project is designed as a simple front-end application with no backend or database. Everything runs directly in the browser.

## License

This project does not currently specify an explicit license in the repository.
