# Architecture

## Current state

The first implementation is deliberately a small Compose application, not a pile of empty modules. The dashboard is a placeholder. No app-monitoring, usage-tracking, or blocking behavior is active.

## Planned boundaries

As functionality grows, keep these responsibilities separate:

- **App recognition:** A local, versioned catalogue of package identifiers and display metadata.
- **Usage monitoring:** Android-specific adapters that report aggregate foreground usage after explicit user authorization.
- **Blocking coordinator:** Domain rules deciding whether a recognized app should be interrupted.
- **Challenge domain:** Platform-independent challenge definitions, attempts, scoring, hints, and cooldown rules.
- **Challenge providers:** Separate chess, mathematics, programming, physics, and chemistry implementations.
- **Persistence:** Local preferences, usage aggregates, challenge history, and downloaded puzzle data.

## Privacy constraints

- Do not read messages, posts, search history, or feed contents.
- Do not upload app-usage history by default.
- Explain special permissions before requesting them.
- Keep challenge evaluation and adaptive decisions on-device where practical.
- Make monitoring state visible and provide a clear way to pause or disable it.

## Android integration

App visibility, usage access, background execution, and app interruption have Android-version-specific constraints. Select APIs only after documenting their permission requirements and testing on supported devices. Do not treat an accessibility service as a general-purpose or invisible app-locking API.
