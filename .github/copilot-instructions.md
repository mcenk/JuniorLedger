# Copilot / AI Agent Instructions — JuniorLedger

Keep this file concise. It documents the essential, discoverable facts an AI agent needs to be productive working in this repository.

## High-level architecture
- Two main components in the repo:
  - `backend/` — Spring Boot (Java 17) REST API and server-side templates. Key file: `backend/build.gradle` (Spring Boot 4, Java toolchain set to 17). DB: PostgreSQL runtime dependency (`org.postgresql:postgresql`). See `backend/HELP.md` for general Gradle/Spring links.
  - `mobile/` — React Native app (React 19.2, React Native 0.83). Key files: `mobile/package.json`, `mobile/App.tsx`, `mobile/index.js` and platform folders `android/` and `ios/`.

## Developer workflows (commands you can run)
- Mobile (JS/React Native):
  - Install JS deps: `npm install` (repo `mobile/`)
  - Start Metro: `npm start`
  - Run Android: `npm run android` (requires Android SDK/emulator)
  - Run iOS (macOS): ensure CocoaPods are installed, then `bundle install` and `bundle exec pod install` from `mobile/ios`, then `npm run ios`
  - Tests: `npm test` runs Jest (see `mobile/package.json`).
- Backend (Java/Spring Boot):
  - Gradle wrapper available: `./gradlew` from `backend/`.
  - Run app locally: `./gradlew bootRun` (uses Java toolchain 17).
  - Build: `./gradlew build`.
  - Run tests: `./gradlew test`.

## Environment notes and gotchas
- Java: The backend declares a Java 17 toolchain in `backend/build.gradle` — use JDK 17 for local build or let Gradle toolchain provision it.
- Database: Backend expects PostgreSQL runtime (dependency only). Local development may require a running Postgres instance or test profile; check `src/main/resources` and code for datasource config.
- Node / npm: `mobile/package.json` lists `engines.node: ">=20"`. Some packages (e.g. `eslint-plugin-jest`) require specific Node versions (npm may warn on unsupported engines if Node is an uncommon version like v23). Use Node 20.12.x or Node 22 / >=24 for best compatibility when you see EBADENGINE warnings.
- React Native CLI: The mobile side uses `@react-native-community/cli` v20 and corresponding presets; follow `mobile/README.md` for platform-specific setup (Android SDK, Xcode, CocoaPods).

## Project-specific conventions & patterns
- Java package root: `com.mcenk` — Java source lives under `backend/src/main/java/com/mcenk/`.
- Templates/static frontend for backend: `backend/src/main/resources/templates` and `.../static` contain server-served assets if used.
- Mobile native modules: `android/` and `ios/` folders are present — modify native code there when adding native modules.
- Tests:
  - Backend: JUnit Platform (configured in `build.gradle`) with Spring Boot test starters.
  - Mobile: Jest + `react-test-renderer` (see `mobile/package.json` and `__tests__/`).

## Integration points / external dependencies
- Backend depends on PostgreSQL at runtime. If you add features that need DB migrations or new schema, update Gradle dependencies and relevant resource files.
- Mobile interacts with the backend API (search for fetch/axios/http client usage in `mobile/App.tsx` or `mobile/src` if present). When integrating, prefer environment-based URLs (not hard-coded) — check `mobile/` for where base URLs are configured.

## How to make small changes safely (examples)
- To change an API endpoint handler: update Java class under `backend/src/main/java/com/mcenk/..`, run `./gradlew test` then `./gradlew bootRun` to smoke-test.
- To add a JS dependency in mobile: run `npm install <pkg>` from `mobile/`, then run Metro (`npm start`) and test on device/emulator via `npm run android` or `npm run ios`.

## Files worth opening first
- `backend/build.gradle` — dependency and Java/toolchain info
- `backend/HELP.md` — high-level links and reference
- `mobile/package.json` — scripts, engines, RN and React versions
- `mobile/README.md` — RN run/setup steps (Metro, CocoaPods)

## What *not* to assume
- There's no top-level `.github/copilot-instructions.md` prior to this file; if you generate or change code, prefer minimal, well-tested diffs and run relevant tests.
- Do not assume a local Postgres instance exists; mention DB requirements when proposing backend changes.

---
If anything here is unclear or you want more detail on a specific area (build flags, local DB setup, test patterns, or where the mobile app reads backend URLs), tell me which area and I'll expand the guidance and add examples.
