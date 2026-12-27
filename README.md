# Neon Snake

A small, self-contained browser game. It uses no build tools or third-party
libraries: open `index.html` in a browser to play.

## Controls

- Arrow keys or WASD to steer
- Space to pause or resume
- On phones and tablets, use the on-screen direction buttons

## Publish with GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the site whenever you
push to `main`. In the GitHub repository, open **Settings → Pages** and set
**Build and deployment → Source** to **GitHub Actions**. The first deployment
will appear under the repository's **Actions** tab; its Pages URL is also
shown in the workflow run.

The `.venv` folder is intentionally excluded from Git. It was only a local
Python environment and is not needed to run or publish this browser game.
