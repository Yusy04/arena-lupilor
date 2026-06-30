# Arena Lupilor

Website redesign for Arena Lupilor Airsoft Club — private games, professional gear, and tactical MILSIM events in Romania.

Static, single-page site rendered client-side (React + Babel loaded from CDN at runtime).

## Deployment

Pushing to `main` triggers the [GitHub Pages workflow](.github/workflows/deploy.yml), which publishes the site.

**Live site:** https://yusy04.github.io/arena-lupilor/

## Local preview

Serve the folder over HTTP (the runtime fetches the page, so opening the file directly with `file://` won't work):

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```
