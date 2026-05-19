# WRED Creative Technologies

A minimal one-page static website for WRED Creative Technologies.

## Stack

- Plain HTML + CSS
- No build step, no dependencies, no JavaScript framework
- Google Fonts (Cormorant Garamond, Inter) loaded via CDN

## File structure

```
wred-creative-technologies/
├── index.html
├── styles.css
└── README.md
```

## Run locally

Open `index.html` directly in a browser, or serve the folder with any static server:

```bash
# Python 3
python3 -m http.server 8000

# Node (npx)
npx serve .
```

Then visit http://localhost:8000.

## Deploy

This is a static site — deploy it anywhere.

**Vercel**
```bash
npx vercel --prod
```

**Netlify**
Drag the project folder into the Netlify dashboard, or:
```bash
npx netlify deploy --prod --dir=.
```

**GitHub Pages**
Push to a repo and enable Pages on the `main` branch root.

## Notes

- The contact section displays `contact@WREDCreative.com` but the `mailto:` link routes to `Developer@WREDCreative.com`.
- Typography: Cormorant Garamond (serif headlines) + Inter (sans body).
- Fully responsive, mobile-first.
