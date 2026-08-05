# Samarpan Panchal — Portfolio

Personal portfolio website for **Samarpan Panchal**, Senior Content Writer & Content Marketing Expert.

## 🚀 Deploy on GitHub Pages

1. Create a new GitHub repository (e.g. `samarpan-portfolio`)
2. Upload all files in this folder to the repo root
3. Go to **Settings → Pages**
4. Under *Source*, select **Deploy from a branch**
5. Choose **main** branch → **/ (root)** → Save
6. Your site will be live at `https://yourusername.github.io/samarpan-portfolio`

## 📁 File Structure

```
portfolio-site/
├── index.html       ← Main HTML file
├── styles.css       ← All styles
├── main.js          ← Scroll reveal, nav, contact form
├── img-hero.jpg     ← Hero section photo
├── img-about.jpg    ← About section photo
├── img-skills.jpg   ← Skills section photo
└── README.md        ← This file
```

## 🤖 Claude Lab Section

The `#claude` section (between Client Voices and Credentials) is a compact slider showcasing five products built with Claude — Espersam, Phinswell, Comminesh, ConPhy, and Dusk — each with its app logo and a link to its live GitHub Pages deployment. Logos: `logo-espersam.svg`, `logo-phinswell.svg`, `logo-comminesh.svg` (vector — scale to any size), `logo-conphy.png`, `logo-dusk.png` (512×512). Edit the slides directly in `index.html`; styles live under the `/* ---------- CLAUDE LAB ---------- */` block in `styles.css`; both sliders share the `initSlider()` engine in `main.js`.

## ✏️ Customisation

- **Content** — Edit `index.html` directly
- **Colours / fonts** — Edit the `:root` variables at the top of `styles.css`
- **Photos** — Replace `img-hero.jpg`, `img-about.jpg`, `img-skills.jpg` with your own (keep same filenames)
- **Contact form** — The form fires a `mailto:` link. For a real backend form, replace `handleSubmit()` in `main.js` with a Formspree or EmailJS integration

## 🌐 Live Preview (local)

Open `index.html` directly in any browser — no build step required.
