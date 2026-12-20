# yijie-web

Web build, deployed to GitHub Pages by `.github/workflows/pages.yml`.

The site payload is `dist-web.zip` split into base64 text chunks under
`chunks/` (upload channel limitation: UTF-8 snapshots only). The
workflow reassembles, unzips and publishes `_site`.

## Update a build

1. Re-export the web package and re-chunk it (5,000,000 chars per
   chunk, `chunks/part-NNN.b64`).
2. Push the chunk files (one snapshot per chunk).
3. Push `deploy-trigger.txt` last with the new zip sha256; that push
   triggers the Pages deployment. Do not rename the repo: player
   saves are bound to this origin.
