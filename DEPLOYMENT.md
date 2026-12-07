# Deployment notes

This directory is intentionally separate from the research workspace so that only approved public material is uploaded.

## GitHub Pages configuration

- Repository visibility: public
- Default branch: `main`
- Pages source: GitHub Actions
- Public entry point: `index.html`
- HTTPS: enabled by GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes the directory whenever `main` is updated. It can also be run manually from the repository's **Actions** tab.

Upload and deployment use separate jobs. The archive name includes the run ID
and upload attempt, and its exact name is passed to the deployment job. A
bounded metadata check waits up to 60 seconds for the uploaded archive to
become visible. Retrying only the deployment job reuses the successful upload;
rerunning the whole workflow creates a distinct archive name.

## Optional custom domain

The default `github.io` address requires no domain purchase. If a custom domain is added later, configure it under **Settings → Pages → Custom domain** and keep HTTPS enforcement enabled.
