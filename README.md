# Genesis Teodoro: Portfolio

Personal portfolio website for Genesis John U. Teodoro, Software Engineer.

Static site with no build step: `index.html`, `styles.css`, `script.js`.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
# or
python -m http.server 8000
```

## Deploy (GitHub Pages)

1. Push this repo to GitHub.
2. Go to **Settings → Pages**, set source to the `main` branch, root folder.
3. The site will be live at `https://<username>.github.io/<repo>/`.

## Features

- Responsive layout with mobile slide-out menu
- Dark/light theme toggle (remembers your choice, respects OS preference)
- Tabbed experience section with keyboard navigation
- Scroll-reveal animations and count-up stats (disabled with `prefers-reduced-motion`)
- Accessible: skip link, ARIA tabs, focus styles, semantic HTML
