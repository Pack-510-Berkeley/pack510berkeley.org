# Cub Scouts Pack 510, Berkeley, California (`pack510berkeley.org`)

Official static website for **Cub Scouts Pack 510**, a parent-run pack in Berkeley, California, welcoming K–5 boys and girls (Golden Gate Area Council, Herms District, Scouting America). Established in 2026, we explore the outdoors, serve our community, and build youth confidence together!

Built as a **zero-build, dependency-free, vertical-first, mobile-first, WCAG 2.1 AA accessible** single-page static site deployed directly via **Cloudflare Workers Static Assets** (`wrangler.jsonc`).

---

## Repository Structure

```text
.
├── index.html          # Single-page website (semantic HTML5, embedded CSS, minimal mobile nav JS, SEO/OG/JSON-LD)
├── wrangler.jsonc      # Cloudflare Workers Static Assets config (serves ".")
├── .assetsignore       # Excludes repo/config/local files from public web hosting
├── robots.txt          # Search engine indexing rules & sitemap pointer
├── sitemap.xml         # XML sitemap for Google Search Console
├── llms.txt            # AI crawler / LLM discovery summary (llmstxt.org standard)
├── README.md           # Context, editing guide, and agent instructions (this file)
└── assets/
    ├── pack510_workspace_banner_640x264_transparent.png  # Official landscape banner (640x264, used for Open Graph/Twitter previews; do not modify)
    ├── pack510_avatar_2000px.png                         # High-res Pack 510 circular seal master (2000x2000, defringed & anti-aliased)
    ├── pack510-seal-288.png                              # Crisp 2x Retina hero brand seal export (288x288, displayed at 112px/140px)
    ├── pack510-badge-112.png                             # Crisp 2x Retina footer seal export (112x112, ~24 KB)
    ├── favicon-32x32.png                                 # Browser tab favicon (32x32, ~2.8 KB)
    ├── favicon-48x48.png                                 # High-DPI / search favicon (48x48, ~5.6 KB)
    ├── apple-touch-icon.png                              # iOS home-screen icon (180x180 on solid #003F87, ~37 KB)
    ├── east-bay-school.jpg                               # Framed venue photo of The East Bay School entrance (650x370)
    ├── east-bay-hills.svg                                # Custom layered East Bay hills hero horizon divider
    ├── icon-calendar.svg                                 # "Serve Our Community" pillar icon
    ├── icon-location.svg                                 # "Build Confidence Together" pillar icon
    ├── icon-hiking.svg                                   # "Explore the Outdoors" pillar icon
    ├── icon-mail.svg                                     # "Contact & Pack Updates" callout icon
    ├── icon-uniform.svg                                  # "Uniforms & Handbooks" card icon
    └── icon-safety.svg                                   # "Youth Safety & Adult Volunteers" card icon
```

---

## Context & Guardrails (For Future Agents & Contributors)

### Architecture & Deployment
- **Zero-build static site:** Keep all markup, styles, and minimal progressive-enhancement JavaScript cleanly organized in `index.html`. Do **not** introduce React, Vite, Tailwind build pipelines, or `npm` dependencies. The site must remain directly editable in GitHub's web editor and deploy automatically to Cloudflare Workers on push to `main`.
- **Cloudflare deployment files:** Always preserve `wrangler.jsonc`, `.assetsignore`, `robots.txt`, `sitemap.xml`, and `llms.txt`. `.assetsignore` prevents `README.md`, `wrangler.jsonc`, and dotfiles from being served publicly while allowing `index.html`, `robots.txt`, `sitemap.xml`, `llms.txt`, and `assets/`.
- **Stable anchor IDs:** Preserve `#home`, `#calendar`, and `#join` (plus `#about`, `#uniforms`, and `#safety`) so external links and bookmarks never break.
- **Analytics:** `index.html` uses the standard Google Tag Manager container bootstrap (`GTM-WSPHMCFM`, pushing `gtm.start` / `event: 'gtm.js'`) in `<head>` plus the `<noscript>` fallback iframe immediately after `<body>`.

### Brand, Design & Editorial Rules
- **Layout & spacing system:** Mobile-first container (`max-width: 58rem` / `928px`), mathematically ratioed `8px` (`0.5rem`) spacing scale (`--space-1` through `--space-7`), flexible `repeat(auto-fit, minmax(min(100%, 260px), 1fr))` grids, `text-wrap: balance` on headings/subtitle, and `text-wrap: pretty` on body copy.
- **Terminology & core messaging:** Use **Cub Scouts** for the program and group as a whole (and **Cub Scouts Pack 510** for the pack name); reserve singular **Cub Scout** for one individual youth member. Keep core messaging centered on: *"Cub Scouts Pack 510 is a parent-run pack in Berkeley, California, welcoming K–5 boys and girls. Established in 2026, we explore the outdoors, serve our community, and build youth confidence together!"*
- **No em dashes:** Never use em dashes (Unicode `U+2014` or HTML mdash entities) anywhere in titles, headings, body copy, metadata, or docs. Spell out `Berkeley, California` cleanly on its own line in the hero title, and render the council/district line (`Golden Gate Area Council · Herms District`) as understated plain text (no pill, border, or extra dates).
- **Official Palette:** Cub Scout Blue `#003F87`, Deep Blue `#002D62`, Cub Scout Gold `#FCD116`, Crisp White `#FFFFFF`, Soft Surface `#F8FAFC`, Slate Charcoal `#1E293B`.
- **Strict Typography (2 Fonts, 5 Treatments):** Load strictly `Montserrat` (700/800) and `Inter` (400/500/600) with `Arial, sans-serif` fallback. Use only the five CSS tokens: `--text-display` (`h1`), `--text-section` (`h2` and hero location), `--text-sub` (`h3` and hero subtitle), `--text-body` (`p`/`li`, `max-width: 62ch`), and `--text-meta` (nav, buttons, council line, store details, footer).
- **Calendar clarity:** Keep the embedded Pack 510 Google Calendar clean without a separate "Open in New Tab" button so it is never confused with the Golden Gate Area Council calendar (`scoutingevent.com/023`).
- **Official Insignia Handling:** Never stretch, recolor, crop, or add drop shadows to the official Scouting America insignia inside `assets/pack510_workspace_banner_640x264_transparent.png` or `assets/pack510_avatar_2000px.png`.
  - Note: The circular Pack 510 seal (`pack510-seal-288.png`) anchors the hero above the fold while the sticky header uses a clean typographic wordmark (`Pack 510 · Berkeley`) to avoid duplicating the emblem. `pack510_workspace_banner_640x264_transparent.png` remains unaltered for Open Graph / Twitter Card social link previews.
  - Note: `pack510_avatar_2000px.png` (~2.9 MB) is the high-resolution master (edge-defringed and anti-aliased along the outer navy rim with all interior insignia untouched). Use the lightweight exports (`pack510-seal-288.png`, `pack510-badge-112.png`, `favicon-32x32.png`, `favicon-48x48.png`, `apple-touch-icon.png`) in `index.html` to keep initial page load fast.
- **Accessibility (WCAG 2.1 AA/AAA):** Maintain the skip-to-content link (`.skip-link`), single `<h1>` with unbroken heading levels, high-contrast focus states (`:focus-visible`), `prefers-reduced-motion` support, screen-reader external-link text, and keyboard-accessible mobile navigation (`aria-expanded`, `Escape` closes menu and returns focus to `#nav-toggle`).

### Content & Privacy Policy
- **Canonical facts only:** Keep all official Pack 510 details, Scouting America / BeAScout URLs, GGAC Membership Support links, Scout Shop addresses/hours, and the embedded public Google Calendar intact. Do not invent URLs.
- **Youth safety & privacy:** Never publish youth names, photos of children, personal parent contact information, or private/internal Google Drive links on this public site.

---

## Routine Updates

### Calendar Updates (No Code Edits Required)
Meeting dates, hikes, and community service events pull live from the public Pack 510 Google Calendar (`scouts@pack510berkeley.org`). Update the Google Calendar directly and changes appear automatically on the website.

### Toggle the Optional Announcement Banner
In `index.html`, locate the `OPTIONAL ANNOUNCEMENT BANNER` HTML comment directly below `</header>`. Uncomment the `<div class="announcement-bar">...</div>` block, update the message/link, and commit to `main`. Re-comment it when the announcement expires.

### Quick Edits in GitHub (or via Gemini)
1. Open the **Pack 510 Website Editor** Gem in Gemini (or edit directly).
2. Paste `index.html` (or the target section) and describe the update (e.g., *"Uncomment the gold announcement banner for the upcoming Pack Meeting"* or *"Update the annual membership fee"*).
3. In GitHub, open `index.html`, click the **Edit (pencil)** icon, paste the updated code, and click **Commit changes** to `main`.
4. Cloudflare Workers automatically deploys to `pack510berkeley.org` in ~30 to 60 seconds.

---

## Local Preview & Verification

No build step is required. From the repository root, start a local static server:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/` and verify:
- Responsive vertical layout with zero horizontal overflow at **375px** (mobile), **768px** (tablet), and **1280px+** (desktop).
- Mobile hamburger menu toggle, link click auto-close, and `Escape` key focus return.
- Skip-to-content link via `Tab`, contrast compliance, zero em dashes, and valid JSON-LD metadata.

---

## Next Steps / Maintenance Checklist

- [ ] **Deploy to `main`:** Commit and push `index.html`, `robots.txt`, `sitemap.xml`, `llms.txt`, `.assetsignore`, `README.md`, and `assets/` to `main`, then verify the live Cloudflare Workers deployment at `https://pack510berkeley.org/`.
- [ ] **Submit Sitemap & Verify Tag:** Submit `https://pack510berkeley.org/sitemap.xml` in Google Search Console, verify `https://pack510berkeley.org/llms.txt` loads publicly, and confirm `GTM-WSPHMCFM` fires events in Tag Assistant / GA4 Realtime.
- [ ] **Verify Social Link Previews:** Test sharing `https://pack510berkeley.org/` in iMessage, Slack, or Facebook/Open Graph debugger to confirm the title, description, and banner preview render cleanly.
- [ ] **Annual Program-Year Review (Late Summer / Fall):** Double-check the annual Scouting America membership fee (`$234`), GGAC Membership Support form URL & District Executive contact, Scout Shop hours (Piedmont, Pleasant Hill, Marin Council, Online), and meeting time/location at The East Bay School.
- [ ] **Optional Future Enhancements:**
  - Add a lightweight `1200x630` PNG social share card (`assets/og-card.png`) if a higher-resolution Open Graph image than the `640x264` banner is desired.
  - Add any future subpages to `sitemap.xml` and `llms.txt` if the site expands beyond a single page.

---

## Contact

- **Families & Prospective Visitors:** `leaders@pack510berkeley.org`
- **Pack Family Mailing List:** `families@pack510berkeley.org`
- **Public Calendar / Backend Admin:** `scouts@pack510berkeley.org`
