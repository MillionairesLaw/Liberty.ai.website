# Liberty AI — Website

Marketing site for **Liberty AI**, an AI-powered legal assistant. Built as a
dependency-free static site: plain HTML, CSS, and vanilla JavaScript — no
build step required.

## Structure

| File         | Purpose                                              |
| ------------ | ---------------------------------------------------- |
| `index.html` | Single-page site: hero, features, pricing, FAQ, CTA  |
| `styles.css` | All styling (dark navy + gold theme, responsive)     |
| `script.js`  | Nav, scroll-reveal animations, stat counters, signup |

## Run locally

Open `index.html` directly in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

The site is fully static, so it works on any static host:

- **GitHub Pages** — Settings → Pages → deploy from the `main` branch root
- **Netlify / Vercel / Cloudflare Pages** — point at the repo, no build command needed

## Notes

- The "Request Access" form is front-end only. Wire it to a mailing-list or
  CRM endpoint in `script.js` when ready.
- Update copy, pricing, and stats directly in `index.html`.
