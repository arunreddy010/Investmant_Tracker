# Deployment options

The app is static (HTML/CSS/JS only), so it can be hosted on any static provider. Below are quick recipes you can use to publish a live link.

## GitHub Pages (recommended for quick public link)
1. Create a new GitHub repository and push this project.
2. In repository settings, enable **Pages** using the `main` branch and `/` (root) folder.
3. Pages will expose a URL like `https://<your-username>.github.io/<repo-name>/`. Use `index.html` as the entry point.

## Netlify (drag-and-drop)
1. Zip the repository contents or drag the folder into https://app.netlify.com/drop.
2. Set the publish directory to the repository root (where `index.html` lives).
3. Netlify will give you a live link (e.g., `https://<site>.netlify.app`).

## Vercel
1. Run `vercel` in the project root (or import the repo in the Vercel dashboard).
2. When prompted, set the **framework preset** to **Other** and the **output directory** to `.`.
3. Vercel will produce a live deployment URL and keep it updated on each push.

> Note: This environment cannot push to external hosting services, so you'll need to run one of the above steps in your own account to obtain a public link.
