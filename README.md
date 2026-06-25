# J & B — Backyard BBQ Invitation

A clean, modern, mobile-first single-page invitation site for Josh & Brian's backyard BBQ
(Saturday, July 11 · Wallkill, NY). Plain HTML + CSS + a touch of vanilla JS — no framework, no
build step. Deploys to Vercel with zero config.

## Files

| File         | What it is                                                       |
| ------------ | ---------------------------------------------------------------- |
| `index.html` | The whole page: nav + all sections + footer                      |
| `styles.css` | Brand styling (Ink / Plum / Bone / Coral, Poppins + Montserrat)  |
| `script.js`  | Sticky-nav state, mobile hamburger menu, smooth scroll-spy       |

## Swapping in real photos

Every photo slot is a labeled placeholder. Find them by searching the code for:

```
[PHOTO PLACEHOLDER]   ← in index.html comments
data-photo            ← the placeholder <figure> element
```

To use a real image, replace the `<figure class="photo" data-photo>…</figure>` block with:

```html
<img src="images/your-photo.jpg" alt="Describe the photo" class="photo-img" />
```

(Add a `.photo-img { width:100%; border-radius:24px; }` rule, or keep the `photo` styling.)

## Run it locally

It's static, so anything that serves a folder works. Easiest:

```bash
# Option A — Python (preinstalled on macOS)
python3 -m http.server 5173
# then open http://localhost:5173

# Option B — Node, no install
npx serve .

# Option C — just open the file
open index.html
```

## Push to GitHub

```bash
git add -A
git commit -m "Build J & B BBQ invitation site"

# Create the repo and push (GitHub CLI):
gh repo create jb-bbq --public --source=. --remote=origin --push

# …or manually, if you made the repo on github.com first:
git remote add origin https://github.com/<you>/jb-bbq.git
git branch -M main
git push -u origin main
```

## Deploy to Vercel

Zero config — Vercel serves the static files as-is.

**Dashboard:** Import the GitHub repo at [vercel.com/new](https://vercel.com/new). Framework
preset = **Other**, no build command, output dir = root. Click Deploy.

**CLI:**

```bash
npm i -g vercel        # if you don't have it
vercel                 # preview deploy
vercel --prod          # production deploy
```

Pushes to `main` auto-deploy to production once the repo is linked.
