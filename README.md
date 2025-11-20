# Investmant_Tracker
All about tracking Investments

## Authentication & database prototype
- A simulated cloud database connection is established automatically when the page loads.
- Use one of the demo logins to unlock live price fetching:
  - `demo@tracker.in` / `demo123`
  - `investor@clearcut.in` / `securepass`
- Sessions persist locally so you remain signed in on refresh until you log out.

## Run / deploy locally
- Serve the app from the repo root with any static server (for example: `python3 -m http.server 8080`).
- Open `http://localhost:8080/index.html` in your browser to use the tracker.
- The current environment cannot publish a public link automatically, but the app is fully static and ready for GitHub Pages, Vercel, or any static host.
