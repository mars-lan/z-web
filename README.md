# z-web

Static website for **Z**, served from [z-web.app](https://z-web.app) on Cloudflare Workers.

- **Production:** [z-web.app](https://z-web.app), [www.z-web.app](https://www.z-web.app)

## Setup

Requirements: Node.js with Corepack (Yarn 4.18+) and a Cloudflare account with the `z-web.app` zone.

```sh
corepack enable
yarn
yarn cf auth login
```

## Local development

```sh
yarn dev
```

Serves the `public/` directory through `cf` (Wrangler bundler under the hood).

## Deploy

```sh
yarn deploy
```

Builds and deploys the `z-web` Worker (see `cloudflare.config.ts`). Custom hostnames `z-web.app` and `www.z-web.app` are attached in the Cloudflare dashboard. When editing DNS, leave existing Google Workspace MX and TXT records on the zone unless you are migrating email.
