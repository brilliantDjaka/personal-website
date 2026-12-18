# Brilliant Djaka — Personal Website

Personal portfolio and blog built with [Hugo](https://gohugo.io/) and the [Toha](https://github.com/hugo-themes/toha) theme (modern portfolio + blog layouts), deployed to GitHub Pages at **https://brilliantdjaka.my.id/**.

## Requirements

- [Devbox](https://www.jetify.com/devbox) (provides Hugo, Go, Node.js, and Dart Sass — see `devbox.json`)
- Or the same tools installed locally

## Development

```bash
devbox shell
npm ci
hugo server -D
```

Live dev server: http://localhost:1313/

The `Toha` theme is imported as a Hugo module (`go.mod`) pinned to a specific commit. Node dependencies (Tailwind CSS, Alpine, icons, etc.) are installed from `package-lock.json`.

To preview over a tailnet, bind to all interfaces and set the base URL:

```bash
hugo server --bind 0.0.0.0 --baseURL http://<tailscale-ip>:1313/
```

## Content

- **Profile / homepage:** `data/en/author.yaml`, `data/en/site.yaml`, `data/en/sections/*.yaml`
  - Section order is controlled by each section's `weight` (lower comes first)
  - Skills, Projects, and Certifications use SVG icons under `assets/images/sections/`
- **Blog posts:** `content/blog/<slug>/index.md` (page bundles; images next to `index.md`)
- **Site config:** `hugo.yaml`
- **Custom theme overrides:** `layouts/partials/`, `assets/styles/modern/custom.css`

Create a new post:

```bash
hugo new content/blog/<slug>/index.md
```

## Deployment (GitHub Pages)

The repo is `brilliantDjaka/personal-website`, served from the custom domain `brilliantdjaka.my.id`. Pull requests/deploys are handled by `.github/workflows/hugo.yaml`:

- Installs Hugo extended `0.169.0`, Go `1.27.4`, Node `24`, Dart Sass `1.108.2`
- Runs `npm ci` and `hugo --gc --minify`
- Uploads `public/` as the Pages artifact and deploys it

Push to `main` to trigger a deploy.

## Redirects

- `blog.brilliantdjaka.my.id/*` → `https://brilliantdjaka.my.id/blog/*` (301, Cloudflare Redirect Rule)
