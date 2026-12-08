# Business Operations Portfolio (Static Site)

A purely static, bilingual (ZH/EN) interactive portfolio website ready for GitHub Pages deployment.

## Directory Structure

```text
.
├── index.html          # Main static page (HTML + CSS + JS)
├── assets/
│   └── portrait.jpg    # Web-optimized portrait (EXIF stripped, downscaled to 400x533)
├── robots.txt          # Blocks search engine crawling & image indexing
├── .nojekyll           # Disables Jekyll processing on GitHub Pages
├── .gitignore          # Excludes OS temporary files
└── README.md           # Deployment instructions
```

## Deploy to GitHub Pages

1. Create a new repository on GitHub (recommended: use a generic repository name without personal identifiers, e.g., `ops-portfolio`).
2. Upload all files and folders inside this folder (`index.html`, `assets/`, `robots.txt`, `.nojekyll`, `.gitignore`, `README.md`) to the root of the `main` branch.
3. Go to **Settings → Pages**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)`
   - Click **Save**.
4. Wait 1–2 minutes for deployment to finish.

## Privacy Measures Included

- **Search Engine Exclusion**: `robots.txt` (`Disallow: /`) plus `<meta name="robots" content="noindex, nofollow, noarchive, nosnippet, noimageindex, nocache">`.
- **Source Code Obfuscation**: Name, email, and birth date are stored as encoded strings and decoded in the browser at runtime.
- **Image Hardening**: EXIF/Photoshop metadata stripped, downscaled to web display size (`400x533`), transparent overlay shield, and right-click/drag disabled.
