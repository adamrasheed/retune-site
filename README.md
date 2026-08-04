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

Retune 2 went live on the App Store **2026-07-27**, so `V2_LIVE` is now `true`. There is a
single source of truth near the top of `index.html`:

```html
<script>
  var RETUNE = {
    V2_LIVE: true,
    APP_STORE_URL: "https://apps.apple.com/us/app/retune-guitar-tuner/id6789782801"
  };
  document.documentElement.dataset.v2live = RETUNE.V2_LIVE ? "true" : "false";
</script>
```

- `V2_LIVE: true` (current): V2 messaging is primary ("New · Retune 2", "out now").
- `V2_LIVE: false`: eyebrow reads "Retune 2 · Coming soon", the hero notes the tuner is free today
  and V2 lands as a free update. The App Store badge points at the live app either way.

Copy for both states lives in the DOM behind `.pre-only` / `.live-only` classes; the attribute above
toggles which shows. **Flip the one boolean, nothing else.**

The flag sat at `false` for a week after 2.0 shipped, so the page told visitors a released version
was "coming soon". If a future version ships behind a flag like this, flipping it is part of
shipping, not a follow-up.

The App Store listing is renamed to **"Retune - Guitar & Bass Tuner"** in app version 2.1, so the
`<title>`, the badge `alt` text, the schema.org `name`, and the OG/Twitter titles now lead with
guitar and bass. The URL and app-id are unchanged.

## Pricing / Pro framing

The app is a free download. **Retune Pro** is a one-time unlock (no subscription) covering the
**tuning editor**, the metronome, and iCloud sync. The site states this plainly (no pricing table).
See the `.pro-note` blocks and the What's New changelog `Pro`/`Free` tags.

**Pro grants a tool, never content.** Write it as "Pro unlocks the editor, and the editor builds
tunings of your own", not as "Pro gets you extra instruments". The distinction is not pedantry:
the free tier is exactly `BuiltInPresets.all` in `../preset-tuner/`, so what a free user can tune
changes whenever that list changes, and copy written as a content bundle goes stale silently. This
has now gone wrong three times across the App Store listing and this site.

Before writing or editing any Pro or free-tier claim here, read `BuiltInPresets.all` and count. As
of app **2.1** it holds eleven presets: nine guitar tunings, plus standard bass and standard
ukulele. **7-string is deliberately Pro-only** and is asserted as such by
`BuiltInPresetsTests.testSevenStringIsDeliberatelyProOnly`.

**Match the version that is live, not the version in the app repo.** These are not always the same
thing, and copy that runs ahead of the binary is the same failure as copy that lags it: it sends
people to a free download that cannot do what the page promised. The bass/ukulele copy on this
site was written to land only once 2.1 was approved, for exactly that reason.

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
