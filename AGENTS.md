# AGENTS.md — The Bethany Particle EPK

## Project Overview

This is a **static, single-page HTML Electronic Press Kit (EPK)** for **The Bethany Particle** (Ari & Bethany).

* **Stack:** Plain HTML5, Tailwind CSS via CDN, Google Fonts (`Inter`), and minimal inline vanilla JavaScript.
* **Build step:** None. There is no `package.json`, Node.js runtime, bundler, or backend server.
* **Publish directory:** Project root (`.`).
* **Entry point:** `index.html`.

## Files in This Package

* `index.html` — Complete self-contained EPK website.
* `band-photo.jpg` — Band press photo (user may also provide `01-20261206_132449(1).jpg`; `index.html` falls back to that filename automatically).
* `AGENTS.md` — These agent instructions.
* `README.md` — Quick human setup guide.

## Guardrails (Do Not Change Without Asking)

* Keep all HTML, styling, and JavaScript inside the single `index.html` file. Do **not** convert this project to React, Vite, Next.js, or split out `.css`/`.js` files.
* Keep the faded-black, minimal visual style and layout intact.
* Do **not** alter the approved band bio, booking email (`thebethanyparticle@gmail.com`), or DistroKid album URL (`https://distrokid.com/hyperfollow/thebethanyparticle/the-burden-of-a-soul?ref=release`).
* Always ask before running terminal commands that create external repositories, authenticate accounts, deploy publicly, or modify DNS settings.

## Pre-Deploy Checklist

1. Verify `band-photo.jpg` exists in the project root.
   * If only `01-20261206_132449(1).jpg` is present, ask the user before renaming a copy to `band-photo.jpg` (web-safe filename with no parentheses, also avoids a console 404 before fallback).
   * Check image file size; if it is significantly larger than 1.5 MB, offer to create an optimized web copy (\~1200–1600px wide) while keeping crisp portrait quality.
2. Verify `index.html` opens cleanly with zero missing assets and no broken links.
3. Make sure no temporary files, `.DS_Store`, or unused test files are included in the deployment.

## Recommended Free Publishing Options

Ask the user which option they prefer (recommend Option 1 for easy updates):

1. **GitHub + Netlify / Cloudflare Pages / Vercel (Recommended)**
   * Initialize a Git repository in this folder and push to a new GitHub repo.
   * Connect the repo to Netlify, Cloudflare Pages, or Vercel as a **static site**:
     * Build command: *(leave blank / none)*
     * Publish / output directory: `.` (root)
2. **Direct CLI Deploy (Fastest, no Git repo required)**
   * Netlify Drop (manual browser drag-and-drop at `app.netlify.com/drop`), OR
   * Cloudflare Pages (`npx wrangler pages deploy .`), OR
   * Netlify CLI (`npx netlify-cli deploy --prod --dir=.`).
3. **Custom Host via SSH**
   * Only if the user already owns web hosting and supplies SSH details.

## Post-Deploy Verification (Run Every Time)

After publishing, open and check the live HTTPS URL:

* Confirm the page renders cleanly on both desktop and mobile viewports.
* Confirm the band photo loads properly and the `#photo-fallback` box is hidden.
* Confirm **Copy Bio**, **Copy Album Link**, and **Copy Email Address** work and display the toast message.
* Confirm the **Listen on All Platforms** button points to `https://distrokid.com/hyperfollow/thebethanyparticle/the-burden-of-a-soul?ref=release`.
* Confirm zero 404 errors in the browser console.
* **Social Link Preview Upgrade:** Once the final live URL is known (e.g., `https://thebethanyparticle.netlify.app`), offer to update `og:image` and `twitter:image` in `index.html` from relative `band-photo.jpg` to the full absolute URL (`https://.../band-photo.jpg`), and add `og:url`, then redeploy so texts and emails show the band photo preview card.

## Clean Deployment Note

When deploying, remind the user that `AGENTS.md` and `README.md` are harmless if ignored, or can be excluded via hosting ignore rules if they prefer only `index.html` and `band-photo.jpg` publicly accessible.