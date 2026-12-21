# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A single-page static website deployed to GitHub Pages at `www.trumpprogressbarpage.com`. It shows the real-time percentage of Donald Trump's second presidential term (Jan 20, 2025 – Jan 20, 2029) as a silhouette fill animation and odometer, plus an embedded endless runner mini-game with a Firebase leaderboard. It also hosts a promo popup for a third-party IQ test app, gated behind a URL query param.

No build system. No dependencies to install. The core application lives in `index.html`; a handful of standalone HTML files are thin app-store redirect/landing pages for Instagram bio-link promos.

## Development

Open `index.html` directly in a browser, or serve locally:

```bash
python3 -m http.server 8080
```

There is no build, lint, or test tooling in this repo — verify changes by opening the page(s) in a browser (and testing mobile/in-app-browser behavior on a real device or via UA spoofing, since several flows key off `navigator.userAgent`).

Deploy by pushing to the `main` branch — GitHub Pages serves it automatically via the `CNAME` file (`www.trumpprogressbarpage.com`).

## Architecture

### `index.html`

Everything for the core site lives here, in four logical sections:

#### 1. Progress bar (inline `<script>`, ~lines 586–845)
- `START`/`END` constants define Jan 20 2025 and Jan 20 2029 (UTC).
- `getRealPct()` computes the live percentage.
- `renderSilhouette(pct)` clips the filled silhouette image from the top: `inset(pct% 0 0 0)` drains it downward visually. `pct=0` → full, `pct=100` → empty.
- `renderOdometer(pct)` slides 10-digit CSS columns (`translateY(-Xem)`) to show the value. Digits are built once by `buildOdometer()`.
- The odometer color interpolates from orange (`#FD9F0F`) to red (`#FF3B30`) as `displayedPct` diverges from `realPct`, driven by `updateOdometerColor()`.
- **Boot animation**: silhouette drains from 0→TARGET over 6 s; odometer rolls 99.99→TARGET over 4.4 s. Skippable.
- **Physics**: `displayedPct` decays toward `realPct` each frame using `retain = 0.55^dt` (exponential decay). Live update runs every 60 s via `setInterval`.

#### 2. Trump Runner mini-game (IIFE, ~lines 847–1399)
Canvas-based Dino-style runner. Launched by tapping the silhouette (`#sil-wrap`; the old Skip button was removed) or `window._startTrumpGame()`.
- `phase` state machine: `'intro'` → `'playing'` → `'over'`
- Double jump (2 jumps per airborne period), increasing speed, red block obstacles with political labels, spinning coin collectibles in 3 tiers.
- Score is stored as raw integer (divide by 1000 for %). HUD shows score as `X.XXX%` and running total progress bar %.
- Milestones (0.1%, 0.25%, 0.5%…) trigger large floating text.
- Combo multiplier for consecutive coin collection (max ×5). Invincibility frames after coin collection.
- Sprite images: `trump_run_1–4.webp`, `trump_jump.webp`, `trump_jump_rise.webp`, `trump_fall.webp`, `trump_idle.webp`, `trump_land.webp` (WebP copies of the PNGs). `loadSprites()` requests them only when the game opens; until each has loaded, `getCharImg()` falls back to the silhouette.
- Sounds: `point.wav` (obstacle passed), `starTouched.mp3` (coin), `gameoversound.mp3` (death), `tick.wav` (live minute update).

#### 3. Firebase leaderboard (ES module `<script type="module">`, ~lines 555–584)
Uses Firebase JS SDK v12 loaded from CDN (no npm).
- Firestore collection `scores`, fields: `name` (string, uppercased, max 20 chars), `score` (float, the `X.XXX%` value), `ts` (epoch ms).
- Scores are added with `addDoc` on every game-over submit (one doc per game, not upsert).
- `window._saveScore(name, scoreVal)` and `window._getLeaderboard()` are exposed as globals so the game IIFE can call them without module coupling.
- Leaderboard renders top 10 by score desc with 5 s timeout and `localStorage` cache (`lb_cache`).
- Player name persisted in `localStorage` (`playerName`) and auto-submitted on retry.

#### 4. App promo popup (inline `<script>`, ~lines 1401–1478)
Inert unless triggered by a `?promo=iqtest`/`adhdtest`/`autismtest` query param (what the redirect pages below send; it is copied into sessionStorage and stripped from the URL) or, failing that, `sessionStorage.getItem('promo')`. Either way it never affects normal visitors landing on `/` directly. One shared popup serves both apps; the `PROMOS` config object maps the key to that app's eyebrow text, App Store name, icon (`promo-icons/<key>.png`, a 256px copy of the App Store artwork saved locally) and App/Play Store URLs, and the popup's eyebrow, title and icon are set from it at runtime. Add a new app promo by adding a `PROMOS` entry — do not duplicate the popup markup/script.
- Markup (`#iqp-overlay`, `#iqp-card`, etc.) sits in the body near the bottom, styled in the main `<style>` block; overlay uses `backdrop-filter: blur()` over the real (unmodified) homepage content behind it.
- On mobile (iOS/Android UA), for **non**-in-app browsers it also attempts an immediate redirect to the App/Play Store (popup already showing underneath); backups appear if the page is still visible after ~2.5 s (checked live via `document.hidden`, not a sticky flag — a transient native "leave app?" prompt can blur/hide the page without actually navigating away).
- For **known in-app browsers** (Instagram/FB/TikTok/Snapchat/etc., matched via UA regex) it skips the blind auto-redirect entirely — an unsolicited store navigation can hang or wipe the page in these WebViews — waits for a tap on Continue; backups appear after ~4 s regardless.
- Tapping Continue retries the store link with a real user gesture; if that also stalls, the backup buttons appear plus (in-app browsers) a fixed-position arrow pointing at the browser's own menu button (top-right), telling the user to open the page in an external browser.
- A quit button (and an "×" on the card) hides the popup and cleans `?promo=...` off the URL via `history.replaceState`, leaving the user on the normal homepage.
- The popup is shown immediately in every case (never a blank "nothing happened" moment). Continue is a real `<a href>`. Backups revealed in `#iqp-stuck`: iOS → `x-safari-https://` (escape in-app browser to Safari, iOS 17+) and `itms-apps://`; Android → `intent://…scheme=market` (Play Store app, auto-fired after a failed Continue) and an `intent://` to Chrome; plus Copy link and the raw store URL.
- iPadOS (Mac UA + touch) is treated as iOS. Desktop shows the popup with an App Store button and a Google Play link.

#### 5. IQ app promo card (inline `<script>` at the end of the body)
`#iq-card`, a small fixed card at the bottom left linking to the IQ app through `/go/iq-app-store/` and `/go/iq-google-play/` (the App Store URL there carries `pt`/`ct` campaign parameters, the Google Play URL a `utm` referrer). Hidden by default; shown only when the visitor is not in Instagram's in-app browser, did not come from instagram.com, has no `promo` popup running and has not closed it before (`localStorage.iqCardHidden`). Phones see only their own store.

#### 6. Analytics (Cloudflare Web Analytics, no cookies)
The beacon is in `index.html`'s head. Cloudflare Web Analytics has no custom events, so events are counted as page views of small noindex pages that carry the same beacon:
- `go/iq-app-store/`, `go/iq-google-play/`: store clicks from the promo card. Each counts a view, then forwards to the store (keep their store URLs in step with the card).
- `e/game-played/`: one game played, loaded in a hidden iframe by `trackGamePlayed()` when the game opens and on every retry.
The bio-link pop-up's store buttons are not counted, to keep that in-app-browser flow unchanged. `/go/` and `/e/` are disallowed in `robots.txt`.

### Standalone app-store redirect pages

Separate from `index.html`, used as Instagram bio-link landing pages for third-party apps. All five are identical in pattern (differ only in the promo key, title and store URLs). **Phones (iOS incl. iPadOS, Android) are sent straight to the App Store / Play Store** from these pages. The page itself shows the app icon, "Opening…" and a "Tap here if nothing happens" link to the store. If it is still visible after 3 s (checked live via `document.hidden`), it falls through with `location.replace('/?promo=<key>')` to the homepage popup, which has every backup. Desktop goes straight to `/?promo=<key>`. The store URLs are duplicated here from `PROMOS` in `index.html`, so keep them in sync when changing a store link. The fallback URL must stay **relative** and carry the key in the query: sessionStorage is per-origin, so a link opened over `http://` lost it on the hop to `https://www` (this once caused an iPhone visitor to see nothing at all). `index.html` copies the param into sessionStorage and strips it with `history.replaceState`. Cloudflare's "Always Use HTTPS" is also on for the domain. The files are kept as separate filenames so old or cached bio links keep resolving.
- `iq-test.html`, `iqapp.html`, `IQTEST.html` → promo key `iqtest`, except about 20% of iOS visitors (`IOS_SPLIT`), who get promo key `iqtest2` (a second IQ app, "IQ Test - Cognitive Exam", id6476054624; same Android app). The draw is stored in `localStorage.iqIosApp` so a visitor keeps the same app, and the page's icon/name and the `/?promo=` fallback follow it. These three files are identical copies; edit one and copy it over the others.
- `adhdapp.html` → promo key `adhdtest`
- `autismapp.html` → promo key `autismtest`

## Key constraints

- The silhouette uses two layered images: `trump_silhouette_filled.png` (clipped, behind) and `trump_silhouette_empty.png` (unclipped, in front). The empty outline must always be fully visible; only the fill is clipped.
- The odometer format is always `XX.XX%` (5 chars + `%`). `buildOdometer` must be called with a string of that shape before `renderOdometer` is used.
- Firebase API key is public (Firebase security rules enforce write-only from the browser; reads are open for leaderboard).
- Any code path in the app-store-redirect flows that checks "did the browser navigate away" must re-check live state (e.g. `document.hidden`) at the moment it acts, not latch a sticky flag from a past `blur`/`visibilitychange` event — in-app browsers (esp. Instagram) can fire those on a native interstitial without any real navigation, which permanently soft-locks a sticky-flag implementation on a blank page.
