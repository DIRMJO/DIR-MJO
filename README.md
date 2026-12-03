# DIR MJO — Portfolio

Single-page portfolio (plain HTML/CSS/JS, no build step) with an installable app mode.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole website, including the Admin panel |
| `manifest.webmanifest`, `sw.js`, `icons/` | Makes the site installable as an app |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Publish on GitHub Pages

Put every file in the repository root (keep the `icons` folder), then
Settings → Pages → Deploy from a branch → `main` / `/ (root)`.

## Add videos yourself (Admin)

1. On the site press **Admin** (top menu) and enter your PIN.
2. Press **+ Add Video** (under Selected work), paste the YouTube link, write the title,
   choose *Selected Work Grid* or *Featured Showreel*.
3. First time only: open **GitHub Live Sync** and fill in your GitHub username, repository name and a token
   (github.com → Settings → Developer settings → Fine-grained tokens → only this repository → Contents: Read and write).
4. Press **Save & Publish Live**. Visitors see it in about 1 minute.

## Remove a video (any time)

1. Press **Admin** and enter your PIN.
2. Every video card shows a **Remove** button (the ones that were already on the site and the ones you added).
3. Press **Remove**, confirm, and it disappears for everybody in about 1 minute.
   (GitHub Live Sync must be filled in once — see above.)
4. Added a showreel by mistake? Press **Remove this showreel** and the original showreel comes back.

The PIN only hides the admin buttons on the page. What really protects your site is the GitHub token:
keep it private and never share it.

## After editing code files

If visitors still see an old version, change `CACHE = 'dirmjo-v3'` in `sw.js` to `dirmjo-v4`.
