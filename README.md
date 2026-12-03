# seventheic.com

My personal blog — a static website where I write about cybersecurity, systems, and things I'm learning as I build.

## Contents

- `index.html` — blog home / landing page
- `blog/` — individual posts
- `2025-07-28-linux-hardening.html` — *Linux hardening* write-up

## Tech

Plain, dependency-free **HTML/CSS** — no build step and no framework. Every page is a standalone file, which keeps the site fast and trivial to host.

## Running locally

Any static file server works, for example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying

Serve the repository root as-is on any static host (GitHub Pages, Cloudflare Pages, Netlify). No build command is needed; the output directory is the repo root.
