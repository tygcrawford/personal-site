# personal-site

My personal site, built with [Astro](https://astro.build) and Tailwind CSS and hosted on Cloudflare Workers.

## Editing content

All of the site's text lives in `src/data/*.json` (about, experience, projects, education, skills). Edit those files and push; Cloudflare rebuilds the site.

## Development

Requires Node 24 (see `.nvmrc`; run `nvm use`).

| Command           | What it does                              |
| ----------------- | ----------------------------------------- |
| `npm install`     | Install dependencies                      |
| `npm run dev`     | Start the dev server at `localhost:4321`  |
| `npm run build`   | Build the static site into `dist/`        |
| `npm run preview` | Serve the built site locally              |
| `npm run preview:cf` | Build and serve locally with Wrangler, as Cloudflare does |
| `npm run deploy`  | Build and deploy to Cloudflare manually   |

## Deploying (Cloudflare Workers)

The repo is connected to Cloudflare Workers Builds; every push to `master` deploys. `wrangler.jsonc` tells Cloudflare to serve the static `dist/` folder.

- Build command: `npm run build`
- Deploy command: `npx wrangler deploy`
- Non-production branch deploy command: `npx wrangler versions upload`
- Environment variable: `NODE_VERSION=24`
