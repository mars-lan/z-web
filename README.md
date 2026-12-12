# z-web

Static website for **Z**, served from [z-web.app](https://z-web.app) on Cloudflare Pages.

- **Production:** [z-web.app](https://z-web.app), [www.z-web.app](https://www.z-web.app)
- **Preview:** [z-web.pages.dev](https://z-web.pages.dev)

## Setup

Requirements: Node.js with Corepack (Yarn 4.18+) and a Cloudflare account with the `z-web.app` zone and the `z-web` Pages project.

```sh
corepack enable
yarn
yarn wrangler login
```

## Local development

```sh
yarn dev
```

Serves the `public/` directory through Wrangler Pages.

## Deploy

```sh
yarn deploy
```

Uploads `public/` to the `z-web` Pages project (see `wrangler.jsonc`). Custom hostnames `z-web.app` and `www.z-web.app` are attached in the Cloudflare dashboard. When editing DNS, leave existing Google Workspace MX and TXT records on the zone unless you are migrating email.