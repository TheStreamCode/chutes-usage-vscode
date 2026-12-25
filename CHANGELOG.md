# Changelog

All notable changes to Chutes Usage Monitor are documented in this file. The
format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.7] - 2026-11-08

### Fixed

- Marketplace listing now links to the GitHub repository.

## [0.5.6] - 2026-11-08

### Changed

- Treat an uncapped monthly payload as pay-as-you-go: the dashboard shows a **Pay-as-you-go**
  billing label, no monthly price or monthly cap, and hides the Plus/Pro Plan Limits reference.

### Fixed

- Skip usage windows with no used, limit, or remaining values, so the uncapped monthly payload no
  longer renders a blank billing-cycle card.
- Keep showing the 4-hour rate-limit window, daily request quota, and PAYG credit from `/users/me`.

## [0.5.5] - 2026-08-08

### Changed

- Stopped persisting dashboard account snapshots in webview state. Only the Plan Limits collapsed
  preference is retained.
- Removed the unrelated `/pricing` request. Plan reference prices and PAYG discounts are clearly
  identified as public references, while account-specific limits are shown only when returned for
  the current plan; unavailable values use `--`.
- Tightened host-to-webview projections and runtime validators so quota rows and unknown fields
  cannot cross the message boundary.
- Improved accessibility with contrast-safe light-theme accents, live sync announcements, truthful
  progressbar values, semantic section headings, and text labels for low or exhausted PAYG credit.
- Limited per-chute quota fallback requests to five concurrent calls.

### Security

- Updated development dependencies to clear known advisories.

## [0.5.4] - 2026-08-01

### Changed

- Maintenance release with no user-visible changes.

## [0.5.3]

### Security

- Hardened webview state handling with runtime validation for extension messages and cached
  payloads.
- Replaced the generic DOM attribute sink with explicit safe properties and tightened the webview
  CSP.
- Switched dynamic text updates to an explicit text-only DOM sink, resolving the remaining CodeQL
  XSS and unvalidated-redirect findings.
- Kept API-key removal compatible with the minimum supported VS Code version and added macOS
  uninstall cleanup paths.

## [0.5.2]

### Changed

- Clarified trademark and third-party terms in the documentation.

## [0.5.0]

### Added

- Added a **PAYG credit** tile to the plan snapshot showing your current pay-as-you-go account
  balance (from the Chutes `GET /users/me` `balance`), the credit that funds requests once your
  subscription caps are exceeded. This is distinct from the existing PAYG discount reference.
- The credit tile turns amber when the balance runs low (under `$5`) and red when it reaches zero,
  so a depleting balance no longer goes unnoticed.
- Added a `PAYG credit` line to the status bar tooltip.
- Improved plan snapshot accessibility: each figure is now an ARIA-labelled group that announces
  its `label: value` to screen readers.

## [0.4.5]

### Fixed

- Removed the retired $3 Base plan from the Plan Limits reference.
- Kept packaged fallback limits and normalized pricing payloads aligned to the current Plus and Pro
  subscription tiers.
- Stopped deriving a Base plan from the former $3 monthly subscription price.

## [0.4.2]

### Fixed

- Fixed a critical visibility bug where `[hidden]` was being overridden by `display:
flex/grid/inline-flex` declared on the same elements, causing the loading skeleton, the stale
  banner, the per-card stale badge, and the current-tier badge to stay visible regardless of state.

## [0.4.1]

### Fixed

- Fixed a memory leak where the next-refresh ticker (`setInterval` 1 s) was never cleared; the
  ticker now pauses on `visibilitychange` and is cleared on `pagehide`.
- Fixed `persistCollapsed` so the Plan Limits collapsed preference is saved even when no cached
  state exists yet.
- Fixed a stuck refresh button after reopening the side panel from a `loading` cached state; the
  button now stays enabled when the render comes from cache.
- Made the next-refresh countdown accurate by passing `refreshIntervalMs` from the extension host
  to the webview through `WebviewStateMessage`; configuring `chutesUsageVscode.refreshIntervalSeconds`
  now updates the footer countdown immediately.
- Polished the hover state for the current tier and made the compact status bar handle `null` USD
  values cleanly (`$--/$--` instead of `$0.00/$0`).

## [0.4.0]

### Added

- Redesigned the dashboard with a modern, minimal look aligned to chutes.ai: pure-black background
  on dark themes, pill buttons, mint pill badges for units and stale state, headline-violet section
  titles, natural-case copy (no more `// AWAITING API KEY`), generous whitespace.
- Made the webview theme-aware: backgrounds, foregrounds, borders, and description text now follow
  `--vscode-*` tokens; mint and violet stay only as accents on progress bars, status dot, badges,
  and section titles. Light and high-contrast themes are now first-class.
- Eliminated the dashboard flicker. The webview now mounts the DOM once and updates it in place via
  cached `Text` node references and `style.setProperty('--progress-w', ...)`. No more
  `app.innerHTML = ''` on every refresh; focus, scroll position, and hover state survive each tick.
- Removed all infinite glow / scan / pulse animations. Only `fadeIn 0.3s` (one-shot at mount) and
  the progress-bar `width` transition remain. Skeleton shimmer and the refresh spinner are gated
  behind `prefers-reduced-motion`.
- Added accessibility: `role="progressbar"` with `aria-valuemin/max/now` on every metric card,
  `role="status" aria-live="polite"` on the stale banner, `role="alert" aria-live="assertive"` on
  the error state, `aria-label` on icon-only buttons, `aria-hidden="true"` on decorative dots and
  codicons, and a full `prefers-reduced-motion: reduce` block.
- Persisted the last known dashboard state with `vscode.setState/getState` (schema-versioned) so
  reopening the side panel no longer flashes a `Loading…` empty state. The Plan Limits collapsed
  preference is also persisted.
- Added a current-tier highlight in the Plan Limits comparison (the tier matching
  `PlanInfo.planName` shows a `current` badge), per-card stale badge for windows with
  `status === 'stale'`, and a `refresh in Ns` countdown in the footer.
- Made the Plan Limits section collapsible with `aria-expanded` / `aria-controls` and remembered
  the open/closed state across sessions.
- Replaced the long status bar text with a compact summary backed by a new
  `summarizeStatusBarCompact`. The status bar now shows `$(graph) Chutes $X.XX` by default,
  escalates to `$(graph) Chutes 4h $X.XX/$Y` past 75%, and to `$(warning) Chutes …` with
  `statusBarItem.warningBackground` past 90%. Errors use `$(error) Chutes` with
  `statusBarItem.errorBackground`. Loading uses `$(loading~spin) Chutes` and a missing key uses
  `$(key) Chutes`.
- Switched the warning, external-link and arrow glyphs to real Codicons (`codicon-warning`,
  `codicon-link-external`, `codicon-arrow-small-right`). The codicon font is bundled into
  `out/webview/` from `@vscode/codicons` at build time.
- Hardened the webview Content-Security-Policy: a per-load random nonce is now required for the
  `<script>` tag, and `font-src`/`img-src` directives are scoped to `webview.cspSource` (`img-src`
  also allows `data:`).

## [0.3.2]

### Security

- Hardened webview-to-extension message handling and external link opening with an HTTPS allowlist.

### Changed

- Reduced quota refresh fan-out by using aggregate quota usage when available before falling back
  to per-chute requests.
- Plan limits reference now uses current pricing data.

## [0.3.0]

### Changed

- Renamed the extension display name to `Chutes Usage Monitor` for a clearer identity across the
  Marketplace and VS Code UI.
- Updated all user-facing references, command categories, view titles, and documentation to reflect
  the new name.

## [0.2.9]

### Changed

- Clarified dashboard reset and key-removal labels so destructive actions are easier to understand
  before confirming them.
- Kept the refreshed dashboard UI and `Plan Limits` guidance from `0.2.8` while polishing the last
  confusing action copy in the current release.

## [0.2.8]

### Added

- Replaced the raw quotas table with a curated `Plan Limits` reference section for Base, Plus, and
  Pro subscription limits.

### Changed

- Refined the dashboard UI with cleaner hierarchy, better narrow-sidebar behavior, and clearer
  onboarding/error states while keeping the existing cyber visual effects.
- Fixed dashboard action behavior so destructive key removal is presented more safely and stale
  refresh failures are surfaced inline.

## [0.2.7]

### Changed

- Refreshed the Marketplace PNG icon artwork while keeping the dedicated single-color sidebar icon
  unchanged.

## [0.2.6]

### Changed

- Refreshed the extension branding with a new Marketplace icon and a dedicated single-color
  Activity Bar/sidebar icon.

## [0.2.5]

### Fixed

- Fixed a webview bootstrap regression that could leave the sidebar blank with only the background
  visible.
- Switched the dashboard webview bootstrap to browser-safe ES modules and added regression tests to
  prevent CommonJS output from breaking the UI again.

## [0.2.4]

### Fixed

- Fixed overlapping refreshes so stale responses and removed API keys can no longer overwrite the
  latest dashboard state.
- Fixed the sidebar to receive the current snapshot as soon as it opens, refresh again when the
  view becomes visible, and keep stale data visible during temporary refresh errors.
- Restored the status bar click action and made runtime settings updates apply immediately without
  reloading the extension.

## [0.2.1]

### Fixed

- Removed the non-working status bar click action and its misleading tooltip hint.

## [0.2.0]

### Changed

- Republished the extension under the new Marketplace identity `mikesoft.chutes-usage-vscode`.

## [0.1.8]

### Fixed

- Switched daily quota sync to prefer `quota_usage/me` with `invocations/stats/llm` as a live
  cross-check.
- Show `--` with a sync delay hint instead of a stale `0`, and treat `quota: 0` as `Unlimited`.

## [0.1.7]

### Added

- Added runtime debug logging for quota usage diagnostics.

### Fixed

- Avoid showing a stale `0` daily usage value when live quota usage cannot be verified.

## [0.1.6]

### Fixed

- Fixed daily quota usage so live request counts override stale daily values from subscription
  payloads.
- Switched quota usage fetching to documented per-chute endpoints and aggregate multi-entry
  responses correctly.

## [0.1.5]

### Changed

- Refreshed the packaged extension icon colors.

## [0.1.2]

### Added

- First public-ready release with stabilized usage parsing, daily quota usage support, and an
  improved sidebar UI.

## [0.0.9]

### Changed

- Improved plan and tier handling.

## [0.0.8]

### Fixed

- Improved daily quota handling.

## [0.0.7]

### Changed

- Improved compatibility with live Chutes usage payloads.
- Improved plan summary details.

## [0.0.6]

### Fixed

- Improved API response parsing resilience.

## [0.0.5]

### Changed

- Improved plan summary and usage visibility.

## [0.0.4]

### Changed

- Refreshed the sidebar UI.

## [0.0.3]

### Changed

- Improved usage parsing and quota labeling.

## [0.0.2]

### Fixed

- Improved quota parsing and local data cleanup behavior.

## [0.0.1]

### Added

- Initial release.
