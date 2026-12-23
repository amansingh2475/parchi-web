# Parchi Website & Legal Pages

Static pages ready for **GitHub Pages** (free, HTTPS, never sleeps) to satisfy **Google OAuth Branding** and **Google Play Console**.

## Before publishing
Replace `YOUR_SUPPORT_EMAIL@example.com` in:
- `index.html`
- `privacy.html`
- `terms.html`

with your real support email address.

## Host on GitHub Pages
1. Create a **public** GitHub repository (e.g. `parchi-web`).
2. Push the contents of this `web/` folder to the root of the `main` branch:
   ```bash
   cd /Users/amansingh/Documents/Projects/Parchi/web
   git init
   git add .
   git commit -m "Add Parchi home page, privacy policy, and terms"
   git branch -M main
   git remote add origin https://github.com/<your-username>/parchi-web.git
   git push -u origin main
   ```
3. In GitHub → **Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `/ (root)`
   - Click **Save**.

## URLs to paste into Google Cloud & Google Play
- **Authorized domain (Google Auth Platform):** `github.io`
- **Application home page:** `https://<your-username>.github.io/parchi-web/`
- **Application privacy policy link:** `https://<your-username>.github.io/parchi-web/privacy.html`
- **Application terms of service link (optional):** `https://<your-username>.github.io/parchi-web/terms.html`
