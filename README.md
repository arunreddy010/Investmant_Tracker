# Investmant_Tracker
All about tracking Investments

## Authentication & database prototype
- A simulated cloud database connection is established automatically when the page loads.
- Use one of the demo logins to unlock live price fetching:
  - `demo@tracker.in` / `demo123`
  - `investor@clearcut.in` / `securepass`
- Or create your own account in the sign-up tab (saved locally to this browser) and use that login to unlock live data.
- Sessions persist locally so you remain signed in on refresh until you log out.

## Run / deploy locally
- Serve the app from the repo root with any static server (for example: `python3 -m http.server 8080`).
- Open `http://localhost:8080/index.html` in your browser to use the tracker.
- For a public URL, follow the recipes in [DEPLOYMENT.md](DEPLOYMENT.md) (GitHub Pages, Netlify drop, or Vercel). This environment cannot publish the link for you.
