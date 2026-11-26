# Betelhem Wondale — Portfolio

A responsive, light-themed developer portfolio built with plain HTML, CSS, and
JavaScript. It features editorial project case studies, custom CSS project
previews, accessible navigation, and reduced-motion-aware scroll reveals.

## Files

- `index.html` — Portfolio sections, project content, and links
- `styles.css` — Design system, layouts, and responsive styles
- `script.js` — Mobile navigation and scroll-reveal behavior

## Run locally

Open `index.html` directly, or serve this folder with Python:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Updating the portfolio

Edit project descriptions and technology labels in `index.html`. Replace the
CSS-built project previews in the matching `.project-art` containers when
project screenshots become available. Add verified project links to the
relevant case study only when they exist. In the Mindspace case study, update
the implementation-status note with confirmed implemented and planned
functionality before making feature-completion claims.

The visual theme uses the CSS custom properties at the top of `styles.css`.
The résumé, portrait, and favicon are local assets in this folder.
