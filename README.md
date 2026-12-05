# aniket-portfolio

Personal portfolio of Aniket Durve: a single static page (HTML and CSS, no build step), hosted on Vercel.

## Structure

```text
index.html                 the whole site
favicon.svg
vercel.json                caching and security headers
assets/
  Aniket_Durve_Resume.pdf  linked from the Resume buttons
  og.png                   preview image for link sharing
  fonts/                   self-hosted Instrument Serif, Geist, Geist Mono
  img/                     project screenshots
```

## Local preview

Open `index.html` in a browser, or run `npx serve .` and visit http://localhost:3000.

## Updating

Edit `index.html`, replace `assets/Aniket_Durve_Resume.pdf` to update the resume, then commit and push. Vercel redeploys automatically.
