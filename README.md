# ShallowApps

Small, thoughtful apps for Apple devices — from a solo developer in Singapore.

🌐 **[shallowapps.com](https://shallowapps.com)** &nbsp;·&nbsp; ✉️ contact@shallowapps.com

## Apps

### 📺 [ShallowTV](https://shallowtv.com)
A modern, native IPTV and M3U playlist player for every Apple device — macOS, iOS, iPadOS, tvOS, and visionOS.

### 🎛 [Streamline](https://shallowapps.com/streamline/)
An IPTV/M3U playlist editor for Mac. Bulk edit, organize, and clean up playlists with ease.

### [Lumuna](https://lumuna.app/)
A playful virtual makeup mirror for iPhone. [Download on the App Store](https://apps.apple.com/app/id6827463700).

---

This repository contains the source for the marketing site at [shallowapps.com](https://shallowapps.com) — static HTML/CSS/JS, hosted on GitHub Pages.

## Product redirects and search indexing

`shallowtv.html` redirects to `https://shallowtv.com/`; `lumuna.html` redirects to `https://lumuna.app/`. Both use an immediate HTML refresh, JavaScript navigation, a canonical link to the destination, and a clickable fallback. These are static redirect pages, not server HTTP 301 responses. The Lumuna JavaScript redirect preserves query strings and section hashes.

The ShallowApps sitemap lists the homepage, /streamline/ and the M3U editing guide; redirect pages are excluded. Lumuna has its own sitemap at `https://lumuna.app/sitemap.xml`, declared in its robots.txt. Homepage product links and app-list structured data point directly to canonical destinations. Use /streamline/ for internal links. The product page lives at streamline/index.html and the guide at streamline/guides/edit-m3u-on-mac/index.html. The previous HTML URLs redirect to these directories. Keep the shipped translations Mac-only when regenerating assets/streamline-translations.js.
