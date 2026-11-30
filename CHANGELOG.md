# Changelog

All notable changes to Bean & Brew. Newest first. Versions follow [semantic versioning](https://semver.org).

## [Unreleased]

## [1.1.0] - 2026-11-30
### Added
- Grinder setting per bag: save it on the bag, see it on the bag card, and have it filled in automatically when logging a brew, with an option to remember a new setting (#3).
- `beans.grind_setting` column in the database.
- README with features, install steps for iPhone, Android and desktop, how the app works, and recipe sources.
- This changelog.

## [1.0.0] - 2026-11-29
### Added
- Accounts with email and password sign-in, which works inside the iPhone home-screen app.
- Beans, brews and custom recipes saved to Supabase and synced across devices, protected by Row Level Security.
- Offline outbox: changes made without signal sync when the app is back online.
- "Add your own recipe" with timed pour steps, plus edit and delete.
- "Move to my account" to import data from the earlier offline version.

### Changed
- Service worker cache bumped to v2 and now caches the Supabase library.

### Removed
- Sample bags and brews.

## [0.1.0] - 2026-11-27
### Added
- First version: installable offline web app hosted on GitHub Pages.
- 14 recipes, 12 origin profiles, bean matcher, pantry, brew log, ratio calculator, dial-in doctor, and grind guide.
- Export and import backups.
