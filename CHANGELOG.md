# Changelog

All notable changes are documented in this file.

## [1.0.2] - 2026-12-09

### Fixed

- Keep an uncontrolled row closed during a group handoff when React takes longer to commit the state change.

## [1.0.1] - 2026-12-07

### Changed

- Support Node.js 26 alongside Node.js 24 for installation, development, and CI.

## [1.0.0] - 2026-09-29

### Added

- Declared the existing component, type, stylesheet, CSS-variable, data-attribute,
  keyboard, logical-side, and controlled-state surfaces stable.
- Added protected stable publication through the npm `latest` tag with OIDC
  provenance, exact artifact validation, and a SHA-512 manifest.

### Fixed

- Isolated packed-consumer installs from unrelated npm script policy while
  retaining caller registry and network configuration.
- Updated the development-only `undici` resolution used through `jsdom` to a
  patched version.

### Verified

- Rechecked React 18 and 19 consumers, ESM and CommonJS loading, TypeScript,
  SSR and hydration, Vite, bundle budgets, and the public package inventory.
- Ran the automated Chromium, Firefox, and WebKit interaction matrix together
  with keyboard and axe coverage. No physical-device or human screen-reader
  run is claimed for this release.

## [0.1.0-alpha.3] - 2026-09-05

### Fixed

- Preserve the settled visual offset while a controlled parent commits an
  accepted open-side change, removing the one-frame closed-state flash after a
  swipe.
- Reconcile rejected controlled changes after a short authority window and
  animate back to the authoritative side instead of resetting abruptly.
- Wait for the browser motion frame in the direct-theme regression so WebKit
  pointer delivery cannot race its assertion.

### Added

- Add a compact return link and project footer to the standalone 100 and 1,000
  row performance fixtures.
- Verify the real 1,000-row controlled opening trace never drops back to zero
  after reaching its committed reveal.

## [0.1.0-alpha.2] - 2026-09-05

### Fixed

- Expose per-action reveal progress so actions deeper in a multi-action side can
  enter continuously instead of appearing at an already-advanced side opacity.
- Keep the 1,000-row mechanics fixture free of decorative opacity, preventing
  its first action reveal from reading as a flash.

### Added

- Added the stable `--swipe-actions-action-progress` CSS variable on each
  action. Values are clamped from 0 to 1 and account for unequal widths and
  logical edge order on leading and trailing sides.

### Verified

- Added leading and trailing unequal-width action-progress regressions plus
  optional-theme browser coverage across the supported engines.

## [0.1.0-alpha.1] - 2026-09-05

### Fixed

- Settle a previously open grouped row continuously from its current visual
  offset before committing the closed state, preventing handoff snaps and
  large-list flashes.
- Preserve release continuity with a velocity-aware Hermite settle curve so
  short partial swipes return without an abrupt first-frame jump.
- Fade optional-theme action sides directly with reveal progress so actions
  appear continuously during partial drags and settling motion.

### Verified

- Added unit and Chromium, Firefox, and WebKit regressions for continuous Group
  handoff, partial-action reveal, and smooth short-drag returns, including the
  1,000-row performance fixture.

## [0.1.0-alpha.0] - 2026-09-05

### Added

- Compound React components for leading and trailing swipe actions.
- Core, optional theme, and combined stylesheet entrypoints.
- Controlled and uncontrolled open state, group coordination, keyboard access,
  RTL, SSR-safe imports, and browser interaction coverage.
- A documentation website with live examples, grouped navigation, release
  status, project/legal links, and complete search/social metadata.

### Fixed

- Require genuine directional pointer travel for velocity-assisted full-swipe
  activation, including rows that start open, and gate opposite-side reveal
  after crossing closed.
- Keep near-diagonal intent pending until a decisive boundary, coordinate groups
  at committed opening before settle, and preserve interruptible visible motion.
- Remove theme-level content transform transitions so presentation cannot fight
  direct gesture and settle writes.
- Use SSR-safe isomorphic layout effects, verify warning-free React 18 and 19
  hydration from packed consumers, and warn once when Content or side
  components are mounted outside Root.
- Keep the default quality gate browser-free, while running live website and axe
  checks only after browser installation in browser/release workflows.
- Ship Ubuntu-specific visual baselines and a single bundled declaration entry,
  with an isolated packed-tarball Vite consumer.
- Build the distribution before typechecking package self-imports, and verify
  the complete quality gate in a tracked snapshot with no stale `dist` output.
- Declared Node globals for the workflow-policy test so the clean lint gate
  covers its release-shell regressions.
- Corrected the interaction guide's RTL keyboard mapping and added a package
  regression that keeps physical arrow edges aligned with logical sides.
- Stabilized full-swipe arming with a small internal hysteresis band shared by
  visual state and release resolution, without adding a public tuning prop.
- Made the cross-browser fast-flick trace deterministic inside browser frames so
  protocol latency cannot turn the test's intended flick into a stale release.

### Verified

- Repeated pointer cancellation, capture loss, settling interruption, rapid
  swipes, resize, unmount, controlled changes, side removal, RTL, reduced
  motion, interactive descendants, vertical scrolling, Strict Mode, and
  multipointer handling during the final alpha audit.
- Verified Chromium, Firefox, and WebKit browser projects, accessibility scans,
  canonical screenshots, React 18/19 package consumers, bundle budgets, and the
  non-publishing release dry run.

### Limitations

- This prerelease does not publish list lifecycle features such as removal,
  undo, confirmation, async mutation state, or virtualization.
- Nested swipe roots, portals, `asChild`, React Native, and automatic list
  lifecycle ownership are outside the alpha scope.
- Physical Mobile Safari/Chrome Android back-edge behavior and real Bottom Sheet
  integrations remain manual checks; desktop automation is not evidence for
  either environment.
