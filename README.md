# Temporary preview — Lahic Guest House

This repository normally hosts the "Countdown to October 1" page. It is being
used **temporarily** to preview the new **Lahic Guest House by Rustam** website
at the existing Vercel domain (https://october-opal.vercel.app), so Rustam can
see it before the real domain (lahicguesthouses.com) is set up.

- The Lahic site (a static build) is served from the repository root.
- The original countdown page is preserved untouched in **`countdown-backup/`**.

## Restore the countdown page
```bash
# from the repo root
rm -rf en az ru og _astro brand fonts 404.html index.html og.jpg \
       favicon.* apple-touch-icon.png icon-192.png icon-512.png \
       site.webmanifest robots.txt sitemap-0.xml sitemap-index.xml
git mv countdown-backup/index.html index.html
git mv countdown-backup/countdown.mp3 countdown.mp3
git commit -am "Restore countdown page"
git push
```
Or simply revert the commit that added the preview.

The website's source project lives separately (not in this repo).
