# Bayisa Tafese — Personal Portfolio

Static personal portfolio website configured for **GitHub Pages**.

## Project Structure

```text
.
├── .github/workflows/deploy.yml
├── .nojekyll
├── 404.html
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
└── assets/
    ├── certificates/
    │   ├── certificate-1.pdf
    │   └── certificate-2.pdf
    └── images/
        └── bayisa-profile.jpg
```

## How to Deploy on GitHub Pages

1. Create a public GitHub repository (for example `bayisa-portfolio` or `<your-username>.github.io`).
2. Upload **the contents** of this folder so `index.html`, `css/`, `js/`, `assets/`, `.nojekyll`, and `.github/` sit directly at the **root** of the repository (do **not** put them inside an extra subfolder, and do **not** remove `css/` or `assets/` folders).
3. In your GitHub repository, go to **Settings → Pages**:
   - Under **Build and deployment → Source**, choose **GitHub Actions** (recommended, uses `.github/workflows/deploy.yml`), **or** choose **Deploy from a branch** → `main` → `/ (root)`.
4. Wait ~1 minute and open your live site URL shown under **Settings → Pages**.
