# Interlock Roadmap

Interlock starts at version **1.0.0** as a project scaffold. The version number does not imply that planned product features are complete.

## Phase 0 — Foundation
- [x] Establish the Android/Kotlin project identity.
- [x] Add the project overview and MIT license.
- [x] Add Gradle Kotlin DSL build configuration and dependency catalog.
- [x] Add the initial Jetpack Compose dashboard.
- [ ] Generate the complete Gradle wrapper and verify a clean build.
- [ ] Add automated unit and UI tests.

## Phase 1 — App recognition and permissions
- [ ] Document Android package-visibility, usage-access, and background-execution constraints.
- [ ] Add onboarding that explains each permission before requesting it.
- [ ] Build a curated catalogue of the 50 target social-media apps and package identifiers.
- [ ] Detect recognized foreground apps using supported Android APIs.
- [ ] Handle regional variants, renamed apps, and missing packages safely.

## Phase 2 — Challenge framework
- [ ] Define a platform-independent challenge interface and attempt/result model.
- [ ] Add chess puzzles using the Lichess database and comply with its data terms.
- [ ] Add mathematics, programming, physics, and chemistry providers.
- [ ] Require a genuine attempt before hints or solutions.
- [ ] Add configurable solution cooldowns and accessible alternatives.

## Phase 3 — Usage and adaptive rules
- [ ] Measure aggregate usage of recognized apps locally.
- [ ] Add cumulative usage thresholds and configurable rules.
- [ ] Adapt challenge count and difficulty to usage patterns.
- [ ] Add transparent controls, explanations, and a manual override.
- [ ] Keep feed-content classification out of scope until its privacy and reliability costs are justified.

## Phase 4 — Blocking experience
- [ ] Prototype a user-authorized interruption flow.
- [ ] Test across Android versions and manufacturers.
- [ ] Handle reboot, battery optimization, and permission revocation.
- [ ] Provide a clear pause and recovery path to prevent accidental lockouts.

## Phase 5 — Polish and distribution
- [ ] Complete accessibility, localization, and UI polish.
- [ ] Publish privacy documentation and a data inventory.
- [ ] Add release-signing and reproducible-build guidance.
- [ ] Prepare GitHub Releases and evaluate F-Droid inclusion requirements.

## Principles
- Local-first processing wherever practical.
- No inspection of private messages or feed contents.
- Transparent permissions and understandable controls.
- Independent, replaceable challenge providers.
- Never mark a feature complete until it has been tested on a real device.
