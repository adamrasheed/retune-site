# Retune — marketing site

Static site (no build step, no dependencies) for the Retune landing page, hosted on **Vercel**
(Creatix team) at tryretune.com. Plain `index.html` + `privacy.html` + `support.html`.

## V2 redesign (July 2026)

The site was rebuilt for the **Retune 2** launch: a tuner organized around your tunings, now with
custom tunings and support for guitar (6 and 7-string), bass, and ukulele, a metronome, chromatic
mode, and A4 calibration. Design language follows the app itself (black + green, fine borders,
monospaced technical accents, real product screenshots as the hero).

Every product claim on the site was verified against the app source in
`../preset-tuner/` (BuiltInPresets, InstrumentCatalog, TunerMatcher, Paywall, Metronome, Pitch).

### Launch state (important)

Retune 2 is **not yet on the App Store**, so the site ships in a **pre-launch** state. There is a
single source of truth near the top of `index.html`:

```html
<script>
  var RETUNE = {
    V2_LIVE: false,               // ← flip to true the day Retune 2 ships
    APP_STORE_URL: "https://apps.apple.com/us/app/retune-guitar-tuner/id6789782801"
  };
  document.documentElement.dataset.v2live = RETUNE.V2_LIVE ? "true" : "false";
</script>
```

- `V2_LIVE: false` (current): eyebrow reads "Retune 2 · Coming soon", the hero notes the tuner is
  free today and V2 lands as a free update, and no "Get V2" language appears. The App Store badge
  still points to the live app.
- `V2_LIVE: true`: V2 messaging becomes primary ("New · Retune 2", "out now").

Copy for both states lives in the DOM behind `.pre-only` / `.live-only` classes; the attribute above
toggles which shows. **Flip the one boolean, nothing else.**

If the App Store listing is renamed for V2 (the keyword plan proposes
"Retune - Guitar & Bass Tuner"), update the `<title>`, the badge `alt` text, and the schema.org
`name` — the URL/app-id stays the same.

## Pricing / Pro framing

The app is a free download. **Retune Pro** is a one-time unlock (no subscription) covering custom
tunings, bass/ukulele/7-string, and the metronome. Guitar tuning and the nine built-in tunings are
free. The site states this plainly (no pricing table) — see the `.pro-note` blocks and the What's New
changelog `Pro`/`Free` tags.

## Assets

`assets/` holds web-optimized copies of real V2 App Store screenshots and the app icon, exported
from `../preset-tuner/appstore/raw/` and `../preset-tuner/Retune/Assets.xcassets/` with `sips`
(680px-wide PNGs; `og.png` is 1200×630). If final marketing screenshots change, drop replacements at
the same paths/sizes.

The App Store badge (`app-store-badge.svg`) is Apple's official black "Download on the App Store"
artwork — do not restyle, keep min 40px tall with clear space. Pages also carry the
`apple-itunes-app` meta tag for Safari's Smart App Banner.

## Analytics

None is installed, in keeping with the app's privacy positioning. The CTAs carry `data-cta="…"`
attributes (`hero`, `header`, `final`, `footer`) so a privacy-respecting, cookieless analytics
(e.g. Vercel Web Analytics or Plausible) could later attach without adding third-party trackers or
changing markup. Add one only with a deliberate decision.

## Local preview
Open `index.html` in a browser, or `python3 -m http.server 8123` in this folder and visit
`http://localhost:8123` (matches `.claude/launch.json`).

## Deploy
Vercel project `tryretune` (not git-connected — deploy manually):
```sh
vercel deploy --prod
```
`vercel.json` sets `cleanUrls: true` so `/privacy` and `/support` resolve without `.html`.
