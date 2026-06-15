# Jaylon Garza — Portfolio Site

**Live at: <https://jaylongarza.netlify.app/>** — deployed on Netlify.

A single-page portfolio. No build step, no dependencies. Upload these files and you're live:

- `index.html` — the whole site (HTML + CSS + JS in one file)
- `Jaylon_Garza_Resume.pdf` — linked by the "Résumé (PDF)" buttons
- `og.png` — the preview image shown when your link is shared (LinkedIn, iMessage, Slack…)
- `apple-touch-icon.png` — the "JG" icon used when the page is saved to an iPhone/iPad home screen
- `robots.txt` + `sitemap.xml` — help search engines find and index the page

---

## 1. Make the contact form work (2 minutes)

The form is wired for **Formspree** (free). Until you connect it, submitting shows a
"not connected yet" message instead of sending.

1. Go to **https://formspree.io** and sign up (free).
2. Create a new form. Set the email you want messages delivered to.
3. Copy your form endpoint — it looks like `https://formspree.io/f/abcdwxyz`.
4. Open `index.html`, find this line (in the contact section):

   ```html
   <form id="contactForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

   Replace `YOUR_FORM_ID` with your real ID, e.g. `action="https://formspree.io/f/abcdwxyz"`.

5. Save. The form now emails you on submit, with an inline success message, a
   disable-while-sending guard, and a hidden spam honeypot already built in.

---

## 2. Hosting (currently on Netlify, free)

This site is deployed on **Netlify** at <https://jaylongarza.netlify.app/>. To redeploy after
edits, drag the project folder onto <https://app.netlify.com/drop> — or connect the repo for
automatic deploys on every push.

### Alternative: GitHub Pages (free)

1. Create a new GitHub repository (e.g. `jaylon-portfolio` — or name it
   `jaylongarza.github.io` for a cleaner URL).
2. Upload **all the files** (`index.html`, `Jaylon_Garza_Resume.pdf`, `og.png`,
   `apple-touch-icon.png`, `robots.txt`, `sitemap.xml`) to the repo root.
3. In the repo: **Settings → Pages → Build and deployment**.
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)** → Save.
4. Wait ~1 minute. Your site is live at
   `https://<your-username>.github.io/<repo-name>/`
   (or `https://jaylongarza.github.io/` if you used that repo name).

That URL is what goes on your résumé.

### Changing the URL later (e.g. a custom domain)

The site uses absolute URLs (the safe bet for link previews, search engines, and structured
data) built on the current base `https://jaylongarza.netlify.app/`. If you move to a custom
domain later, do a find-and-replace of that base URL in **three files**:

- `index.html` — the `canonical`, `og:url`, `og:image`, `twitter:image`, and the two URLs
  in the JSON-LD `<script type="application/ld+json">` block
- `robots.txt` — the `Sitemap:` line
- `sitemap.xml` — the `<loc>` line

Until then, everything already points at `jaylongarza.netlify.app` — nothing to change.

---

## 3. (Optional) Custom domain — makes the résumé URL look sharp

A domain like `jaylongarza.dev` runs ~$12/year (Namecheap, Cloudflare, Google Domains).
After buying one: in GitHub **Settings → Pages → Custom domain**, enter it and follow the
DNS instructions. Check "Enforce HTTPS" once it verifies.

---

## What's built in

- **Responsive** down to mobile (hamburger menu, stacked layout).
- **Accessible**: skip-to-content link, visible keyboard focus on every link/button,
  screen-reader landmarks, labeled form fields, reduced-motion support, and color contrast
  verified against WCAG 2.2 AA.
- **Works without JavaScript** — scroll animations simply turn off; nothing disappears.
- **Link previews + favicon** — Open Graph/Twitter tags, a generated share image, and a
  forest-green "JG" monogram favicon.
- **Search-engine ready** — `robots.txt`, `sitemap.xml`, a canonical URL, and JSON-LD
  `Person` structured data so the page describes itself to Google and LinkedIn.
- **Print-friendly** — prints cleanly (nav and form hidden) if anyone prints the page.

## Editing later

Everything is plain text in `index.html`:

- **Your numbers** live in the `.metrics` block near the top.
- **Case studies** are the `.card` blocks under `<section id="work">`.
- **Timeline** entries are `.tl-item` blocks under `<section id="experience">`.
- **Colors** are CSS variables at the very top (`--forest`, `--clay`, `--bg`, etc.) —
  change one value and it updates everywhere.
- To swap the résumé, just replace `Jaylon_Garza_Resume.pdf` (keep the same filename).
