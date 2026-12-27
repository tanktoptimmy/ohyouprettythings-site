# ohyouprettythings.app

Static holding/marketing site for **Oh You Pretty Things** (`ohyouprettythings.app`), including App Store–required `/privacy` and `/terms` pages.

## Pages
- `/` — landing page & preview screenshot
- `/privacy` — Privacy Policy (`privacy/index.html`)
- `/terms` — Terms of Use (`terms/index.html`)

## Deploy (Cloudflare Pages)
1. Push this folder to a new GitHub repo.
2. In Cloudflare → **Workers & Pages → Create → Pages → Connect to Git**.
3. Framework preset: **None**, Build command: *(empty)*, Build output directory: `/`.
4. Add custom domain `ohyouprettythings.app`.
