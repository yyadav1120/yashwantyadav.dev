# yashwantyadav.dev

Source for [yashwantyadav.dev](https://yashwantyadav.dev). For now it's a single work-in-progress page. Write-ups on language models and GPU performance will follow.

## How it's built

The site is plain static files in `public/`, with no build step. It's hosted on Cloudflare Workers as static assets, and Workers Builds deploys every push to `main` by running `npx wrangler deploy`. The settings are in [`wrangler.jsonc`](wrangler.jsonc): it serves `public/` and returns `404.html` for unknown paths.

To preview it locally, open `public/index.html` in a browser.
