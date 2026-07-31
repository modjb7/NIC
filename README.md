# இலங்கை அடையாள அட்டை → பிறந்த தேதி Finder (Tamil UI)

A single-file web tool, fully in Tamil, that:
1. Decodes a Sri Lankan NIC number into **birth date, day of the week, gender, and approximate age**.
2. Reverse-calculates the **NIC pattern** (year + day-of-year portion) from a given date of birth + gender. Note: the final serial-number digits are randomly assigned by the government and cannot be reverse-engineered, so this shows a pattern with `X` placeholders, not a real NIC.
3. Includes a clearly labeled **"Sponsored" button** linking to `https://omg10.com/4/11432960` (this is an ad-network redirect link — it's marked as sponsored so visitors know it's an ad, not a core feature).

Works with both:
- **Old format**: 9 digits + V/X (e.g. `962345678V`)
- **New format**: 12 digits (e.g. `199623456789`)

Everything runs **entirely in the browser** — no data is sent to any server.

## 🚀 How to host this for free on GitHub Pages (accessible from anywhere)

1. Create a new repository on GitHub (e.g. `nic-birthdate-finder`).
2. Upload `index.html` (and this `README.md`) to the repo — either via the GitHub website ("Add file" → "Upload files") or via git:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/nic-birthdate-finder.git
   git push -u origin main
   ```
3. In your repo, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`, branch = `main`, folder = `/ (root)`. Save.
5. Wait ~1 minute. Your site will be live at:
   ```
   https://YOUR-USERNAME.github.io/nic-birthdate-finder/
   ```

Share that link with anyone — it works on any device with a browser, no installation needed.

## How the decoding works

- **Old NIC**: digits 1–2 = birth year (assumed 19XX), digits 3–5 = day of year (1–366 for male, 501–866 for female, i.e. +500 offset).
- **New NIC**: digits 1–4 = full birth year, digits 5–7 = day of year (same +500 female offset).

This mapping is long-standing public knowledge about the Sri Lankan NIC numbering scheme.
