# Shelf

Movement flows, earlier sessions, protocols, study walks and notes, served by GitHub Pages at
https://newdldewdl.github.io/shelf/. This repository was called `flows` until 2026-12-18; old
`/flows/` links forward here.

The front page shows the four movement timers to anyone. Everything else, the catalog included,
is sealed: it opens in the browser with the shelf key (AES-GCM-256, key stretched with
PBKDF2-SHA256, 600,000 rounds). Nothing sealed can be read from this repository.

- `index.html`: the front page.
- `f-*.html`: sealed pages (earlier sessions, programs and plans), opened by the shelf key.
- `c-*.html` and the other short-named pages: cards sealed with their own keys.
- Everything else: timers and study walks.

The pages are built by a tool kept elsewhere; this repository holds only what is served.
