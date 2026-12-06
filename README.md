# yashwantyadav.dev

Source for [yashwantyadav.dev](https://yashwantyadav.dev). For now it's a single work-in-progress page. Write-ups on language models and GPU performance will follow.

## How it's built

The site is plain static files in `public/`, with no build step. Cloudflare Pages deploys every push to `main` with these settings:

| Setting | Value |
|---|---|
| Framework preset | None |
| Build command | *(empty)* |
| Build output directory | `public` |

To preview it locally, open `public/index.html` in a browser.
