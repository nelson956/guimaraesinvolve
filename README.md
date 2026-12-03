# guimaraesinvolve.pt

Website of **Guimarães [IN]volve** — single page in English, Portuguese and Spanish.

## How it works
- Hosted for free on **GitHub Pages** (branch `main`, root folder). Every commit to `main` is live in 1–2 minutes.
- `index.html` — the whole site (texts in EN/PT/ES side by side; the language button shows one at a time).
- `logo.png` — official logo (also used as the preview image when the link is shared).
- `CNAME` — the custom domain `guimaraesinvolve.pt`. Do not delete it.
- `img/mural/` — images of the **activity mural** (posters and photos from the association's Facebook/Drive). Full size (max 1100 px) for the viewer, `img/mural/t/` thumbnails (520 px) for the wall. No external plugins or cookies.

## Domain (DNS at dominios.pt)
- `@` → A records 185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153
- `www` → CNAME `nelson956.github.io`
- **Do not change** the MX, SPF (TXT) or DKIM (`*._domainkey`) records — they run the association's email.

## Editing
Open `index.html` on GitHub, click the pencil, change the text in the three languages (`lang="en"`, `lang="pt"`, `lang="es"`) and commit.

### Adding an activity to the mural
1. Export the image as JPG (max 1100 px) into `img/mural/` and a 520 px copy into `img/mural/t/`, same file name (e.g. `2026-diwali.jpg`).
2. In `index.html`, copy one `<figure class="tile">…</figure>` block inside the right year, change the file names, the `alt` text and the date / title / text in the three languages.
3. Keep each year with 4, 8, 12… tiles so the rows stay complete (4 per row on desktop, 2 on mobile).

## Privacy, cookies and accessibility
- `privacy.html` — privacy & cookies policy (EN/PT/ES), covers this site and speakup.guimaraesinvolve.pt. Update the date at the top when it changes.
- No cookies or trackers. Only `localStorage` keys: `involve-lang` (language) and `involve-notice` (cookie notice closed). The notice at the bottom shows until the visitor clicks OK.
- Fonts are self-hosted in `fonts/` (no requests to third parties). Every image needs an `alt` text; `<html lang>` follows the chosen language and `hreflang` links point to `?lang=en|pt|es`.
