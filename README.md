# sightpadReleases

Public Sparkle hosting for **[Sightpad](https://github.com/Frenzyz/sightpad)** (hands-free gaze pointer for macOS).

## Appcast URL (build setting)

Embed this HTTPS URL when running release builds (`SIGHTPAD_SPARKLE_FEED_URL` / Xcode build setting):

```
https://raw.githubusercontent.com/Frenzyz/sightpadReleases/main/appcast.xml
```

It must match **exactly** what ships in each release `Info.plist` (`SUFeedURL` / Sightpad xcconfig wiring).

## Layout

| Path | Purpose |
|------|---------|
| `appcast.xml` | Sparkle 2 rss feed (updated by Sightpad release scripts / `scripts/release-appcast.sh` output copy) |
| `releases/` | Released DMGs (typically `releases/vX.Y.Z/Sightpad.dmg`; URLs referenced from `appcast.xml`) |

## Publishing

DMGs and signatures are uploaded from **local** Sightpad CI after notarization. This repo intentionally has **no** app source—copy artifacts approved by `/scripts/release-upload-appcast.sh` in `sightpad` (`SIGHTPAD_RELEASE_APPROVED=YES` …), then push.

Do **not** commit Sparkle private EdDSA keys.
