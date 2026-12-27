# Oh You Pretty Things — Website

Static holding and marketing website for **Oh You Pretty Things** (`ohyouprettythings.app`), an iOS local-first scrapbook app for places, cafés, and day-trip finds.

Also hosts the App Store–required legal pages referenced in the app:
- `https://ohyouprettythings.app/privacy`
- `https://ohyouprettythings.app/terms`

## Structure
```text
.
├── index.html                  # Landing page
├── styles.css                  # Theme tokens (light & dark mode) & layout
├── privacy/index.html          # Privacy Policy (/privacy)
├── terms/index.html            # Terms of Use (/terms)
└── images/
    ├── favicon.png
    ├── icon.png
    ├── poster-haworth.jpg      # Hero share poster screenshot
    ├── place-haworth.jpg       # Place page screenshot
    ├── places-feed.jpg         # Places feed screenshot
    └── photos-grid.jpg         # Photos grid screenshot
```

## Local preview
No build step or dependencies required. Serve with any static server:
```bash
python3 -m http.server 8000
```
Then open `http://localhost:8000`.

## Deploy (Cloudflare Pages)
1. In Cloudflare → **Workers & Pages → Create → Pages → Connect to Git**.
2. Select `tanktoptimmy/ohyouprettythings-site`.
3. **Framework preset:** None · **Build command:** *(empty)* · **Build output directory:** `/`.
4. Under **Custom domains**, add `ohyouprettythings.app`.

## Contact
Support: [support@praxis-build.com](mailto:support@praxis-build.com)
