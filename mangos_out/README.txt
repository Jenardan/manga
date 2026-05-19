Mango's — static site export
=============================

This is a folder of plain HTML pages. Each route is served as <route>/index.html
so any static host serves clean URLs (e.g. /menu/soudhi-shake) without 404s.

HOW TO HOST
-----------
- Netlify / Cloudflare Pages: drag-drop the whole folder. _redirects is included
  so client-side routes fall back to index.html.
- Vercel: drag-drop or `vercel deploy`. vercel.json handles the rewrites.
- GitHub Pages: enable Pages on the repo root. 404.html will bounce unknown
  paths to /. (GitHub Pages does not support _redirects.)
- Any static server (nginx, caddy, `npx serve`): the folder/index.html layout
  works out of the box. Add a SPA fallback to index.html for unknown routes.

WHY YOU WERE GETTING 404
------------------------
The previous export wrote files like `menu/soudhi-shake.html`, but the app's
internal links use clean URLs like `/menu/soudhi-shake` (no .html). Static
hosts looked for a file at that exact path and found nothing. This export
fixes that by writing each page as `<route>/index.html`.

NOTE ON ANIMATIONS
------------------
The cursor blob, parallax hero, marquee, and floating cards are React +
Framer Motion. Once opened directly from the filesystem (file://) the JS will
not hydrate. On any real HTTP host (Netlify/Vercel/local server) they work.
