# Desi Protein Kitchen

[![Android APK](https://github.com/arifdhamani/desi-diet-guide/actions/workflows/android.yml/badge.svg)](https://github.com/arifdhamani/desi-diet-guide/actions/workflows/android.yml)
[![Web](https://github.com/arifdhamani/desi-diet-guide/actions/workflows/pages.yml/badge.svg)](https://arifdhamani.github.io/desi-diet-guide/)

A bilingual (English / हिंदी) daily meal planner for a high-protein Indian diet, built for someone in
my family who isn't comfortable with English-only nutrition apps and doesn't want to count grams.

**Try it:** https://arifdhamani.github.io/desi-diet-guide/. It's a single file with no external requirements; on a phone, use *Add to Home screen* to install it like an app.

<p>
  <img src="docs/home.png" width="280" alt="English home screen">
  &nbsp;
  <img src="docs/hindi.png" width="280" alt="Hindi home screen with a meal selected">
</p>

## What it does

- Pick one breakfast, one lunch, two snacks and one dinner from familiar home recipes (soya poha,
  egg bhurji, chana chaat, drumstick curry…). Protein and calories add up live against the day's target.
- Veg / egg / non-veg filters, plus "quick" options for leftovers and busy days.
- Oil (teaspoons) and water (glasses) counters with a warning when the oil limit is crossed.
- Every recipe has tips and a caution note, such as portion size, what to skip, or when not to combine foods.
- A weekly grocery checklist, a do's and don'ts page, and a Q&A section for common questions.
- One-tap **Share** sends the day's summary over WhatsApp.
- Full Hindi translation, switchable at any time, with an A+ button for larger text.

## How it's built

| Part | Details |
|---|---|
| `web/index.html` | The whole app: vanilla HTML/CSS/JS in one file, no framework or build step. State is saved per day with `localStorage` and mirrored to IndexedDB. |
| `app/` | Android wrapper in Kotlin: a `WebView` loads the same `web/` folder through `WebViewAssetLoader` (no `file://` access). A JavaScript bridge (`AndroidNativeStorage`) writes state to `SharedPreferences` with `commit()`, so nothing is lost if the app is killed or the phone restarts. |
| CI | `android.yml` builds the debug APK on every push and attaches it as an artifact; `pages.yml` deploys `web/` to GitHub Pages. |

The web folder is the single source of truth. The Gradle build adds `../web` as an asset directory,
so the APK and the website can never drift apart.

## Build the APK

Easiest: open the **Actions** tab, run **Android APK**, and download `desi-protein-kitchen-apk`.

Locally (JDK 17 and Gradle 8.9, or Android Studio):

```bash
gradle assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Notes

The meal targets (about 105 g protein and 1,300–1,400 kcal a day) and the recipe list were set for one
person's plan. They are not medical advice, so check with a doctor or dietitian before using them.
Changing them is a matter of editing the `MEALS` data and the targets at the top of the script in
`web/index.html`.

## License

MIT
