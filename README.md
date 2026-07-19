# MD Nirob Hasan — Portfolio

A single-file, responsive dark-themed portfolio site. No build step, no dependencies.

## Files
- `index.html` — the entire site (HTML + CSS + JS in one file).
- `profile.jpg` — headshot used in the hero. Keep it next to `index.html`. Swap in any square-ish photo with the same name to replace it.

## Run locally
Just double-click `index.html`, or serve it:
```
python3 -m http.server 8000
```
Then open http://localhost:8000

## Deploy to GitHub Pages (free)
1. Create a new public repo. For a personal site at `https://<username>.github.io`, name the repo exactly `<username>.github.io`. Otherwise any name works and the site lives at `https://<username>.github.io/<repo>`.
2. Upload `index.html` and `profile.jpg` (drag-and-drop in the GitHub web UI, or `git push`).
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `root` → Save.
4. Wait ~1 minute; your URL appears on that same Pages settings screen.

## Custom domain (optional)
In Settings → Pages, add your domain, then create a `CNAME` DNS record at your registrar pointing to `<username>.github.io`.
