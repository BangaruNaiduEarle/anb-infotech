# AnB Infotech — coming soon

Static HTML/CSS website. No build step or dependencies to install. Montserrat is loaded from Google Fonts, with Arial as a fallback; the supplied logo is stored locally.

## Run locally
Open index.html in a browser, or run `python -m http.server 8000` from this folder and open http://localhost:8000.

## Deploy to Vercel
Push the contents of this folder (including index.html and assets) to a Git repository. Import it in Vercel. Select Other as the framework preset if needed; no build command is required. Use the repository root as the site root/output (or leave defaults for a static site). Deploy, then open the project's Settings > Domains, add your domain, and follow the DNS instructions shown by Vercel for your domain registrar. Do not remove unrelated email DNS records.

No contact details, analytics, or backend are included. Edit index.html to add them when available. Brand colours are in assets/css/style.css.
