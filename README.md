# Sony Ericsson Müzesi

A dark, editorial-style personal phone collection showcase. Static HTML/CSS/JS; no paid services or build step required.

## Run locally
Open `index.html` in a modern browser. For best results, serve the folder with a local static server (for example VS Code Live Server).

## Add phones
1. Click **YÖNETİM** in the top-right.
2. Fill in brand/model and optional details.
3. Choose a photo (up to 2 MB) and save.
4. Export a JSON backup regularly from the admin panel.

## Free publishing with GitHub Pages
1. Create a free GitHub account and a new public repository, e.g. `sony-ericsson-muzesi`.
2. Upload `index.html`, `style.css`, `app.js`, and optionally `README.md` to the repository root.
3. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. GitHub will provide a free `https://YOUR-USERNAME.github.io/sony-ericsson-muzesi/` address.

You can also deploy the folder to Vercel as a static site.

## Important data note
This first version stores collection records in the browser's `localStorage`. This makes the admin panel usable without accounts or paid services, but changes are only available in the same browser/device and are not automatically shared with other visitors. Use **DIŞA AKTAR** to back up your collection. To make admin changes appear publicly for everyone and sync across devices, connect a free hosted database (for example Supabase) in a next iteration.

The three sample entries are placeholders to demonstrate the layout. Replace or delete them in the admin panel.
