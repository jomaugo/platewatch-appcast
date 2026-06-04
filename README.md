# platewatch-appcast

Sparkle software-update feed for **PlateWatch** (JOOGOX Software / iNaNoS).

- `appcast.xml` — the update feed the app polls
  (`SUFeedURL` → `https://raw.githubusercontent.com/jomaugo/platewatch-appcast/main/appcast.xml`).
- DMG releases are attached to GitHub Releases tagged `vX.Y` and referenced from `appcast.xml`.

Releases are cut from the PlateWatch repo with `./scripts/make_release.sh` (see its `RELEASING.md`).
