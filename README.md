# Try Shleep

A free, calm sheep-counting web app for sleepless nights.

A slow flock drifts over a fence at the pace of relaxed breathing. Follow the sheep and your breath slows with them. No login, no subscription, no ads, no data collected — you just open it and start. The screen dims as you settle and the count quietly fades, so a rising number never becomes a "still awake" scoreboard.

Live site: _add your URL here after deploying_

## Run locally

This is a single static HTML file with no build step and no dependencies. Just open `index.html` in any modern browser:

```
open index.html
```

Or double-click the file. That's it — everything (styles, script, sound, and the inline favicon) is in that one file. The other files are only icons, the web app manifest, and the social share image.

## Deploy

Any static host works. Two easy options:

- **Netlify Drop** — go to app.netlify.com/drop and drag this whole folder in. Deploys in seconds.
- **GitHub Pages** — in the repo, go to Settings → Pages, set the source to the `main` branch, `/ (root)`, and save. It goes live at a `github.io` URL with HTTPS.

Deploy the **whole folder**, not just `index.html` — the home-screen icon, manifest, and link-preview image are separate files that need to sit next to it.

## Files

- `index.html` — the entire app (Try Shleep v12)
- `favicon.svg` — inlined tab icon source
- `icon-32.png`, `icon-180.png`, `icon-192.png`, `icon-512.png` — favicon and home-screen icons
- `manifest.webmanifest` — lets the app install to a phone home screen
- `og-image.png` — 1200×630 social share / link-preview image

## License

MIT — see `LICENSE`.
