# richardtokar.us

The personal website and online resume of Richard Tokar, Computer Technology teacher at OCM BOCES in Camillus, New York.

**[▶ Visit richardtokar.us](https://richardtokar.us/)**

## What's on it

- **Introduction**: who I am, what I teach, and a portrait.
- **What I Teach**: computer hardware and software, networking, and cybersecurity, with optional SUNY dual-enrollment credit.
- **Background**: a short career timeline.
- **Credentials & Education**: degrees, my New York State teaching certification, and industry certifications, with a link to verify them on Credly.
- **Contact & Links**: email, LinkedIn, Credly, and YouTube.
- **Privacy policy** ([`/privacy/`](https://richardtokar.us/privacy/)): for Richard Tokar Pin Stats, a personal app that reads statistics for my own Pinterest account, and for this site.

## How it's built and hosted

The site is one `index.html` file, plus `privacy/index.html` for the privacy policy, each with its styles written into the page. It uses system fonts and loads no frameworks, third-party scripts, web fonts, or analytics.

It's served by GitHub Pages from this repository. The `CNAME` file points the custom domain `richardtokar.us` at it, and `_config.yml` tells Jekyll to publish the `.well-known` folder, which it would otherwise skip.

## Security

- **Content-Security-Policy** (set with a `<meta>` tag): everything is blocked by default. The page allows only its own images, inline styles, and one inline script handler that's allowed by its hash (the fallback that shows a monogram if the portrait can't load). It also blocks `<base>` tags and form submissions, and upgrades insecure requests. If you edit that inline handler, update its hash in the policy, or the browser will block it.
- **Referrer policy**: `strict-origin-when-cross-origin`, so other sites only see the domain, never the full page address.
- **[`/.well-known/security.txt`](https://richardtokar.us/.well-known/security.txt)**: a standard file that tells security researchers how to report a problem. It has an expiry date, so it needs refreshing before then.

## License

Released under the [MIT License](LICENSE). © 2026 Richard Tokar.

## About

Built by [Richard Tokar](https://richardtokar.us), Computer Technology teacher at OCM BOCES.
