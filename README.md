# Cub Scout Pack 510 — Berkeley, CA (`pack510berkeley.org`)

Official static website for **Cub Scout Pack 510** (Berkeley, CA — Golden Gate Area Council, Herms District).

## Repository Structure

```text
.
├── index.html          # Main single-page website (HTML + embedded CSS)
├── wrangler.jsonc      # Cloudflare Workers Static Assets config
├── .assetsignore       # Keeps repo/config files out of public web hosting
├── robots.txt          # Search engine indexing rules
├── README.md           # This file
└── assets/             # Logos and images
    ├── pack510_workspace_banner_640x264_transparent.png
    └── pack510_avatar_2000px.png
```

## First-Time Asset Upload

Copy these two PNG files from Google Drive (`Pack 510 Berkeley > Communications > Branded Assets`) into the `assets/` folder in this repo:

1. `pack510_workspace_banner_640x264_transparent.png` (Header Logo)
2. `pack510_avatar_2000px.png` (Browser Favicon)

## How to Update the Website (via Gemini)

1. Open the **Pack 510 Website Editor** Gem in Gemini.
2. Paste the current `index.html` (or the section you want to change) and describe your edit (e.g., *"Add a gold announcement banner for the January 12 Pack Meeting"*).
3. In GitHub, open `index.html`, click the **pencil (Edit)** icon, paste the updated code, and click **Commit changes**.
4. Cloudflare automatically deploys the updated site to `pack510berkeley.org` in ~30–60 seconds.

## Routine Calendar Updates

Meeting dates, hikes, and service events pull live from the public Pack 510 Google Calendar (`scouts@pack510berkeley.org`). Update the Google Calendar directly—no website code edits required.

## Contact

- **Families & Leaders:** `leaders@pack510berkeley.org`
- **Backend Admin:** `scouts@pack510berkeley.org`
