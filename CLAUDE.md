# KMC Student Portals: instructions for Claude

This repo holds Krista Mashore Coaching's student portal pages. Each program gets one HTML page. It's served by GitHub Pages and shown inside GoHighLevel (GHL) through an iframe. Anything pushed to `main` goes live at `https://logan-kmc.github.io/KMC-Student-Portals/<file>.html` within a few minutes, and GHL picks it up without re-pasting.

**This repo is PUBLIC.** No passwords, keys, client or student names, emails, phone numbers or private links. Never invent a link. If one is missing, leave it `""`.

## Read first

- `README.md`: the program table, tile types, and how to make a portal for a new program.
- `GHL-SETUP.md`: the tested recipe for getting a portal into GHL (Funnel pages vs course lessons), with every embed code, CSS and JS block, plus the lessons learned. Use these exact codes for new portals, modules and products.
- `docs/build-history/`: the plan and the fresh-eyes verification log from each build.

## Files

| File | What it is |
|---|---|
| `37-day-success-plan.html` | The 37-Day Success Plan portal (first one, built 2026-11-19). This is the master copy. |
| `37-day-success-plan-EMBED.html` | Its GHL embed code (iframe + resize listener). |
| `module-5-ad-roadmap.html` | The Module 5 (Facebook ads) portal: a "Start here" Facebook Setup step, then the 5 steps of the Recommended Ad Strategy, with arrows between them (`flow: true`), each opening its tutorial videos. Built 2026-11-24 from the master copy; it adds `flow`, tile `step` lines and 6 icons. Asked-for exception to the brand: Facebook blue (#0866FF) on navy, a tech grid header and Geist Mono labels. Since 2026-12-02 it also has the menu's fun layer in blue: glossy 3D icons by `tone` (fb, sky, indigo) that float, shine, jelly-wiggle and sparkle; steps bounce in and tilt toward the mouse; glossy arrows that nudge forward; drifting bubbles in the header (hidden on phones). The theme lives in this file only. |
| `module-5-ad-roadmap-EMBED.html` | Its GHL embed code (iframe id `kmc-portal-module-5`). |
| `one-to-many-marketing.html` | The One-to-Many Marketing portal, built 2026-12-08 from the Module 5 copy (same blue theme). Flow: Facebook Setup, then How to Film Videos, then a fork (a pink "or" marker, tile `fork: true`) between Create Ads Manually and Create Ads Using Boss. Adds a `steps` tile type (a dropdown inside the dropdown: a row of step cards, each opening its own note and videos), "Coming soon" rows for videos with a title but no link, and `wrench`, `bolt`, `clock` icons. |
| `one-to-many-marketing-EMBED.html` | Its GHL embed code (iframe id `kmc-portal-one-to-many`). |
| `one-to-many-advertising-checklist.html` | The generic Advertising Checklist the One-to-Many portal's top button opens (2026-12-08). Copied from TeamOS `Projects/Ad-Strategy/Recommended-Ad-Strategy-Checklist.html` with real estate taken out: no listing ads, no Housing banner (special ad category only if the business ties into one), no Zillow, no local wording, booked calls count as follow-up, privacy policy optional, staff notes removed. Interactive (ticks and notes save in the browser) with its own Print / Save PDF button. It still has the Cycle phase. |
| `modules-5-10-menu.html` | Menu page: one icon per module (5 to 10), each a `link` tile to that module's portal. Built 2026-12-02 from the master copy, in the house brand. Adds big outlined module numbers (`num`), centered app-style cards tinted by `tone` (aqua, ocean, emerald) with big glossy 3D icons that float, shine, jelly-wiggle and sparkle on hover; cards bounce in and tilt toward the mouse; glossy bubbles drift in the header; no numbers or arrows (Logan asked to remove them); `linkTarget: "_top"` (links replace the whole GHL page instead of opening a new tab), 3 columns, and hides empty blurbs. |
| `modules-5-10-menu-EMBED.html` | Its GHL embed code (iframe id `kmc-portal-modules-menu`). |
| `ghl-course-custom-js.js` | The course Custom JS that resizes the portal inside course lessons. Works for every portal. |

## How a portal page works

- Everything you edit is in the `PORTAL` settings block at the top of the script: `setupMode`, `eyebrow`, title pieces, `subtitle`, `tiles[]`, `footer`. Don't touch the design code for content changes.
- Tile types: `link` (new tab), `calendar` (dropdown, scaled to fit), `embed` (dropdown with any page plus a full-screen button), `voomly` (one Voomly video), `videos` (a list of YouTube, Vimeo, Loom or mp4 videos).
- `setupMode: true` shows dashed "Link needed" tiles. Set it to `false` before students see it, so tiles with no link are hidden.
- The portal posts its height to the parent page (`kmc-hub-height`), and the embed code or course JS resizes the iframe to match. Keep that message contract if you change either side.
- The brand is Onyx Editorial: onyx #0A2E35, emerald #164F50, sapphire #087F7B, paraiba #2FCFC0, moonstone #F5F2EB, pink #F01878 (one call to action per view), Cormorant Garamond + Geist fonts.

## 37-Day portal: open items (as of 2026-11-19)

- **Modules 1 through 4** tile: waiting on the link from Logan (`url: ""`).
- **Tutorials** tile: waiting on the video links, or a decision to hide it.
- Then set `setupMode: false`.
- Live in GHL as a course lesson, with the menu hidden. The course CSS + JS from `GHL-SETUP.md` are in place.

## Module 5 portal: open items (as of 2026-11-24)

- Videos are Voomly: each list item takes `voomly: "<data-id>"` and `ratio: <data-ratio>` from Voomly's embed code (added 2026-12-01; this file only).
- All 13 videos are in (2026-12-01). Only The Cycle has none yet: Logan hasn't sent one, so ask whether that tile stays.
- Each step has an `about` note (objective, plain text, budget/timing tags) shown above its video list. The wording and numbers come from the TeamOS checklist.
- The step order and weeks follow TeamOS `Projects/Ad-Strategy/Recommended-Ad-Strategy-Checklist.html`.
- `setupMode` is `false` (2026-12-01), so The Cycle stays hidden until its video is added. Then it shows on its own, with its arrow.
- Logan is pasting the embed code into GHL.

## Modules 5–10 menu: open items (as of 2026-12-02)

- Every tile `url` is `""`: waiting on the links from Logan (the GHL lesson or page for each module portal).
- Topics (2026-12-02), from the lesson files: 5 Facebook ads; 6 website, CRM and the Mashore Method (`Downloads\KMC Trainings\Modules 5-10`); 7 YouTube, Instagram and TikTok; 8 Google Business Profile and reviews; 9 Canva; 10 marketing a listing (Logan's Modules 5-10 Google Drive folder; the link is private, so it is not in this repo).
- Then set `setupMode: false`.

## One-to-Many portal: open items (as of 2026-12-08)

- 7 manual-ads videos are in (2026-12-08): Reach, Engagement (one video, "How to Run Engagement Ads", replacing the two Module 5 titles), Creating Your Audiences, Retargeting, Pixel, Traffic, Lead. Setup has "Creating a Meta Business Portfolio and Ad Accounts" (replaced the Business Manager and two-factor placeholder). Film has "How to Film Your Videos" (2026-12-09). Still placeholders (`voomly: ""`, shown as "Coming soon"): the other 2 Setup videos (business page, posting videos), Running Listing Ads, Micro Budgeting, The Cycle, and Boss.
- **Not for real estate agents (2026-12-08).** One-to-Many is for any business (coaches, consultants, entrepreneurs), matching the generic Start BOSS Ads skill in Authority OS. No listings, housing or "local" wording: Running Listing Ads was removed, and the Reach note says "the right people", not "local people". These are different videos from Module 5: don't reuse Module 5's Voomly ids. Paste each Voomly `data-id` and `data-ratio` as Logan sends them.
- Video titles and step notes were carried over from Module 5 (Setup, then Reach, Engagement, Retargeting, Traffic & Lead, The Cycle under Create Ads Manually). Boss has one video. Film has one video.
- The Boss tile's note ("Boss sets up your ads for you") is a guess at what Boss does: confirm the wording with Logan.
- 2026-12-08: header title is now "Facebook Ads" (eyebrow still "One-to-Many Marketing"). The Cycle step was removed (Logan asked), so Create Ads Manually has 4 steps. New `download` setting: a pink button under the title (hidden while `url` is "") that opens `one-to-many-advertising-checklist.html` in a new tab. The Meta-skill chat in TeamOS made the ad guide PDFs generic but not this checklist, so it was made generic here.
- 2026-12-09: new `featured` setting: the "Ad Objectives" Voomly video sits between the header and the step tiles, always visible (text left, video right; stacked on phones). Logan wants it watched first because Reach and Engagement ads come before Lead ads. Hidden while `voomly` is "".
- Not in GHL yet.

## Working rules

- Test changes locally first: serve the folder (`python -m http.server`) and open the page at laptop and phone width. Then push, and check the live URL.
- A new program means a new `<program>.html`, a new `<program>-EMBED.html` with a unique iframe `id`, and a row in the README table.
- Commit messages say what changed in plain words.
