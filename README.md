# Samina Haque — personal website

Static site for GitHub Pages. No build step.

## Files

- `index.html` — the website
- `Samina_Haque_CV.pdf` — CV for the "Download CV" button
- `qr.html` — makes a QR code of the live site address

## Publish on GitHub Pages

1. Sign in to GitHub. Create a new **public** repository named `<your-username>.github.io`
   (example: `saminahaque.github.io`).
2. In the repository, click **Add file → Upload files**. Upload `index.html`, `qr.html`,
   `Samina_Haque_CV.pdf` and `README.md`. Click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to
   **Deploy from a branch**, **Branch** to `main` and folder `/ (root)`. Click **Save**.
4. Wait 1–2 minutes. Your site is at `https://<your-username>.github.io/`.

## Make the QR code

1. Open `https://<your-username>.github.io/qr.html`.
2. The QR code points to your site address. Click **Download PNG**.
3. Scan the PNG with your phone to test it before you share it.

## Update the CV

Replace `Samina_Haque_CV.pdf` with a new file of the same name. The button
continues to work.
