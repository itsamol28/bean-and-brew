# Bean & Brew

A personal coffee companion: championship and expert brew recipes, bean origin profiles, a bean pantry, and a brew log that syncs across all your devices.

**Live app:** https://itsamol28.github.io/bean-and-brew/

## Features

| Area | What it does |
| --- | --- |
| Recipes | 14 built-in recipes across V60, espresso, AeroPress, French press, Chemex, moka pot, Clever, and iced/cold brew, including World AeroPress Championship winners and James Hoffmann's methods. Scale any recipe to your dose and brew along with a step timer. |
| My recipes | Add, edit and delete your own recipes with timed pour steps. |
| Bean profiles | 12 origins with flavor profiles, plus guides to processing methods and roast levels. |
| Bean matcher | Pick a brewer to see the best roast, origins and recipes for it, and which bags in your pantry fit. |
| My beans | Track every bag: roast date, rest/peak status, grams left, rating, tasting notes. |
| Brew log | Log each brew (dose, yield, grind, time, rating, notes). Logging subtracts coffee from the bag. |
| Tools | Ratio calculator, a "dial-in doctor" for taste problems, and a grind and temperature guide. |

## Install it on any device

Bean & Brew is a web app you can install like a regular app on any phone or computer. Once installed, it runs full screen, works offline, and syncs your data when you're back online. After installing, open it and sign in on the **Sign in** tab.

| Device | How to install |
| --- | --- |
| iPhone / iPad | Open the live app in **Safari**, tap **Share**, then **Add to Home Screen**. |
| Android | Open the live app in **Chrome**, tap the **⋮** menu, then **Install app** (or **Add to Home screen**). |
| Mac / Windows (Chrome or Edge) | Click the **install** icon at the right end of the address bar, then **Install**. |
| Mac (Safari) | Choose **File**, then **Add to Dock**. |

Your beans, brews and recipes follow your account, so install it on as many devices as you like.

## How it works

| Piece | Role |
| --- | --- |
| `index.html` | The whole app: page, styles and JavaScript in one file. Built-in recipes and guides are written in the code. |
| `sw.js` | Service worker: caches the app so it opens offline. Bump `CACHE` when you change files so phones download the update. |
| `manifest.webmanifest` + `icon-*.png` | Make the site installable as a home-screen app. |
| GitHub Pages | Hosts the site, republishing automatically whenever `main` changes. |
| Supabase (project `bean-and-brew`) | Postgres database and sign-in. The tables `beans`, `brews` and `recipes` hold your data. |

**Security:** every table uses Row Level Security, so each account can only read and change its own rows. The key in `index.html` is Supabase's *publishable* key, which is designed to be public. The secret / `service_role` key must never be committed.

## Making changes

1. Create a branch for the change.
2. Commit the changes to that branch.
3. Open a pull request and review the diff.
4. Merge into `main`.
5. GitHub Pages deploys it within about a minute.

If you change `index.html` or other app files, also bump `CACHE` in `sw.js`, so installed apps update.

Every change is listed in [CHANGELOG.md](CHANGELOG.md). Versions follow [semantic versioning](https://semver.org): MAJOR.MINOR.PATCH.

## Recipe sources

- [George Stanica, 2024 World AeroPress Championship winning recipe](https://worldaeropresschampionship.com/pages/1st-george-stanica-romania-2024)
- [Nemo Pop, 2025 World AeroPress Championship winning recipe](https://aeropress.com/blogs/w-a-c-aeropress-recipes/1st-nemo-pop-australia-2025)
- Tetsu Kasuya's 4:6 method (2016 World Brewers Cup), James Hoffmann's published techniques, Scott Rao's allongé, and the turbo shot from Cameron, Hendon et al. (2020, *Matter*) are paraphrased summaries. Credit belongs to their authors.
