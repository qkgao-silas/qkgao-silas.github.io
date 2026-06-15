# Qingkuo Gao — Personal Academic & Engineering Portfolio

A responsive single-page website built for GitHub Pages with semantic HTML, CSS and vanilla JavaScript.

## Structure

```text
index.html
assets/
  css/style.css
  js/main.js
  images/
  icons/favicon.svg
resume/
LICENSE
```

## Run locally

Open `index.html` directly, or run a local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a public repository named `qkgao-silas.github.io`.
2. Copy all files in this project to the repository root.
3. Commit and push to the `main` branch.
4. Open **Settings → Pages**.
5. Choose **Deploy from a branch**, `main`, and `/(root)`.
6. The site will be available at `https://qkgao-silas.github.io/`.

## Content updates

- Personal and section text: edit `index.html`.
- Theme, spacing and responsive layout: edit `assets/css/style.css`.
- Navigation, lightbox, dialogs and theme switching: edit `assets/js/main.js`.
- Replace images while preserving filenames, or update their paths in `index.html`.
- Add the real CV as `resume/Qingkuo_Gao_CV.pdf`, then replace the disabled CV element in `index.html` with:

```html
<a class="btn btn-secondary" href="resume/Qingkuo_Gao_CV.pdf" target="_blank" rel="noopener noreferrer">Download CV</a>
```

## Items intentionally left conservative

- Award English titles and exact dates should be checked against the original certificates before publication.
- No publication, patent, rank or GPA claims were added because those materials were not provided.
- The YOLOv3 Nano base architecture is not described as original work.

## Image allocation

- Home: formal portrait.
- About: field vehicle debugging.
- Projects: edge detection result, system diagrams, mAP and communication plots.
- Experience: competition and debugging photos.
- Awards: selected certificate thumbnails with click-to-enlarge.

## License

Code is released under the MIT License. Personal images and certificate materials remain the property of their respective owner and are not licensed for reuse.
