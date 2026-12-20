# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- **Stale v1.1.2 labels and privacy policy.** The About, Documentation, Features and Privacy
  pages still offered "Download v1.1.2"; they now point at v1.3.0. The privacy policy is
  rewritten against the v1.3.0 build (versionCode 32): auto screenshot capture is documented as
  the opt-in, off-by-default watcher it is, with its real permission set
  (`READ_MEDIA_IMAGES`, `READ_EXTERNAL_STORAGE` up to SDK 32, `FOREGROUND_SERVICE`,
  `FOREGROUND_SERVICE_DATA_SYNC`, `POST_NOTIFICATIONS`) instead of the removed-watcher wording
  from v1.1.2.

- **Download distribution.** The Download Hub previously pointed at a non-existent
  `v1.0.0` release tag, producing 404s, and displayed the SHA-256 of an empty string as
  a placeholder checksum. The official signed universal APK
  (`momostack-v1.0.apk`, 20,622,157 bytes) is now published as the
  [v1.0 GitHub Release](https://github.com/Bilal140202/momostack/releases/tag/v1.0)
  with a `SHA256SUMS.txt` manifest, and every download link, checksum block, and
  verification command across the site and documentation references the real artifact
  (SHA-256 `aa247e8ee60a9daf540dac70f0b1f3386e3a88da980358cbd575e1ec16d60531`).
- **Outbound link policy.** All visible GitHub page links (nav buttons, footer
  repository/license/source links, and creator profile buttons) were removed from the
  site in favor of the creator's canonical site, [ansaribilal.com](https://ansaribilal.com).
  The MIT license link now points to the Open Source Initiative text.

### Planned

- Dark/light theme toggle for the landing site (dark remains the default).
- Lighthouse CI workflow with performance budgets.
- Optional on-device vault export to encrypted JSON for user-controlled backups.

---

## [1.3.1] — 2026-12-20

### Fixed

- **Notification permission.** Requested after onboarding dismissal instead of racing the
  welcome dialog, with a persistent Grant banner in Screenshot Vault and Settings (Open
  Settings fallback when permanently denied) and requested alongside photo permission when
  enabling auto-capture.

### Added

- **Extracted URLs.** Screenshot detail lists every URL found in the OCR text, each in its
  own block with Copy and Open buttons.
- **“Saved to MomoStack” popup** for auto-captured screenshots, matching shared links, with
  Copy Text action.
- **Momo notification icon** — white Momo silhouette status-bar icon on all notifications.
- Release: [v1.3.1 GitHub Release](https://github.com/hamza140202/link-vault/releases/tag/v1.3.1)
  (versionCode 33, APK SHA-256 `dafa8f70e9af7c712a399e553aedf3ef58062b10c2db67600ad1c6464f0837f4`).

## [1.3.0] — 2026-12-19

### Added

- **Auto screenshot capture, restored.** An opt-in toggle brings back automatic capture of new
  screenshots. Each capture is read with on-device OCR and offered back through a copy-text
  notification; the image and its text stay on the phone.
- **Onboarding.** A first-run walkthrough sets up capture and explains the vault before the
  first link is saved.
- **Bookmark import.** An exported bookmark file from a browser imports with its folders;
  anything already saved is skipped instead of duplicated.
- **Vault Insights.** An overview screen shows item counts, most-saved sites and categories,
  duplicates to clean up, and the space offline copies take.
- **Indus Appstore listing.** MomoStack is live at
  [indusapp.store/lot5plt4](https://indusapp.store/lot5plt4), alongside the signed APK on the
  [v1.3.0 GitHub Release](https://github.com/hamza140202/link-vault/releases/tag/v1.3.0) (versionCode 32, APK SHA-256 `288db6ee88a1720d7c790aadb8d33b05d2339fd5028f3e1ded5ea3329ad87e89`).

## [1.1.2] — 2026-12-13

### Fixed

- **The share sheet listed MomoStack three times.** The manifest carried the App Link filter, the
  `momostack://save` fallback and a `SEND` filter three times over (`text/plain`, `text/*`, `*/*`),
  and Android returns one chooser row per matching filter. Each filter now appears once, and the
  catch-all `*/*` that offered MomoStack for files it cannot handle is gone; `image/*` stays so a
  shared screenshot still reaches the Screenshot Vault.
- **Android 15 killed the screenshot watcher, and then the app at launch.** A `dataSync` foreground
  service is capped at six hours in any 24-hour window for apps targeting API 35 or higher. The
  watcher had no `onTimeout` override, so the system killed the process with a
  `RemoteServiceException`; starting it again while the budget was spent threw
  `ForegroundServiceStartNotAllowedException` inside `Application.onCreate`. The service now stops
  itself in `onTimeout` and posts a notice that says why capture paused, `start()` reports whether
  the service really started, and the Screenshot Vault toggle tells the user when Android refused
  instead of showing capture as on when it is not.

## [1.1.1] — 2026-12-12

### Added

- **Android Auto Backup.** The two databases and the screenshot folder are covered by
  `backup_rules.xml` and `data_extraction_rules.xml`, so a reinstall restores the vault from the
  user's own Google account. Manual export is unchanged and remains the only route on a phone with
  no Google account.
- **An https save link.** `https://bilal140202.github.io/momostack/save/?url=...` opens the app and
  saves the link with no share sheet, verified with `assetlinks.json` and a `momostack://save`
  fallback.

### Fixed

- The Screenshot Vault read "1 saved items" for a single item. Four screens also carried hardcoded
  version strings three releases old; all of them now read `BuildConfig`.

## [1.1.0] — 2026-12-12

### Changed

- **Targets Android 16 (API 36)**, the level Play requires for a new app since 31 August 2026.
  AGP 8.13.2, Gradle 8.13, compileSdk 36.
- **Rotated the release key.** The key used up to 1.0.16 had been committed to the public
  repository, so every build from 1.1.0 on is signed with a new certificate and cannot update over
  an older install.
- The privacy document and README now name the metadata endpoints the app contacts, and disclose
  Google ML Kit's own usage metrics, instead of claiming nothing leaves the device.

### Fixed

- The bottom navigation wrapped "Categories" onto a second line at narrow widths.
- The Gradle wrapper jar was missing, so a fresh clone could not run `./gradlew`.

## [1.0.15] — 2026-11-02

### Added
- **Full Note Document Export:** Export and share entire notes in multiple formats (`.txt`, `.doc`, `.md`, `.html`) directly from the Note Editor or Notes list via Android Sharesheet or direct download.
- **Undo / Redo Support:** Complete state-preserving undo and redo buttons added directly to the note editing toolbar with transaction stack navigation.
- **Verification Manifest:** Official signed universal release APK `momostack-v1.0.15.apk` (SHA-256 `a62cb5831dffa9f8e33c52a311dbe2bdf807fdc0d7c0a7ae235533e2d89d4bbc`).

---

## [1.0.0] — 2026-10-20

The production debut of both the MomoStack Android application experience documentation
and the complete Obsidian Editorial landing site.

### Added — Android Application

- Universal share-sheet link capture from Chrome, YouTube, X, Reddit, Instagram, and Substack
  with sub-100 ms background metadata resolution.
- OpenGraph parser extracting titles, high-resolution posters, domain favicons, estimated
  read times, and topic tags.
- Tracker sanitizer stripping `utm_*`, `fbclid`, `gclid`, share tokens, and affiliate hashes
  before persistence.
- On-device OCR vault powered by Google ML Kit neural models with tap-to-copy transcription.
- Long-press offline PDF archival via headless WebKit rendering pipeline.
- 1-tap copy notes scratchpad with full-screen distraction-free focus editor and autosave.
- Thirteen pre-structured topic vaults (AI/ML through Quick Inbox) with auto-tagging.
- Local SQLite persistence in the app kernel sandbox — no cloud, no account, no sync.

### Added — Landing Site

- Multi-page static site: homepage, features deep dive, zero-telemetry privacy audit,
  operational docs, download hub, and creator story.
- **Obsidian Editorial** design system: Space Grotesk display + Instrument Serif italic
  accents + Inter body + JetBrains Mono data labels, on an obsidian canvas with hairline
  structure and a single indigo accent.
- Full motion engine: preloader with counter curtain, word-level kinetic headline, custom
  lerped cursor, scroll-progress hairline, IntersectionObserver reveal system, ambient
  parallax, magnetic buttons, 3D phone tilt, screen switcher with per-screen glow, live
  URL-sanitizer sandbox, eased stat counters, spotlight cards, FAQ accordion, dual kinetic
  marquee, and giant footer wordmark with live local clock.
- Interactive URL sanitizer playground running the genuine stripping logic in-browser.
- Launch film showcase with cinematic frame treatment.
- Momo mascot mood studio (five expressions from the SVG suite).
- Zero-cloud comparison table, FAQ section, and SHA-256 verification block with one-tap copy.
- Full `prefers-reduced-motion` and touch-device degradation paths.
- SEO foundation: canonical URLs, Open Graph, Twitter cards, and JSON-LD `SoftwareApplication`
  structured data.

### Added — Repository Infrastructure

- Automated GitHub Pages deployment via `actions/deploy-pages@v4` on every push to `main`.
- Contribution workflow (`CONTRIBUTING.md`), security policy (`SECURITY.md`),
  release history (this file), AI-agent conventions (`AGENTS.md`), and issue templates.
- `.gitignore` covering OS and editor artifacts.

### Design Decisions

- **No emoji in website UI.** All site iconography is inline SVG with a consistent 1.8 px
  stroke; emoji remain exclusive to in-app product surfaces.
- **Single shared stylesheet.** All six pages draw from one `main.css` so design-token
  changes propagate site-wide in one edit.
- **GitHub Pages over Netlify.** The site is pure static with no build step; Pages'
  push-to-deploy workflow removes any need for an external host. Netlify remains a
  drag-and-drop fallback if needs change.

[Unreleased]: https://github.com/Bilal140202/momostack/compare/v1.0...HEAD
[1.3.1]: https://github.com/hamza140202/link-vault/releases/tag/v1.3.1
[1.3.0]: https://github.com/hamza140202/link-vault/releases/tag/v1.3.0
[1.0.0]: https://github.com/Bilal140202/momostack/releases/tag/v1.0
