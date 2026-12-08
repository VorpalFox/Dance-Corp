# CLAUDE.md

General conventions (language, coding style, naming, git workflow, commit messages) live in the user-level CLAUDE.md. This file only holds what is specific to Dance Corp.

## Tracking Files

- Known issues: [Documentation/KNOWN_ISSUES.md](Documentation/KNOWN_ISSUES.md). It also lists the known deviations from the coding style (Improvements, Code style to harmonize).
- Missing features: [Documentation/MISSING_FEATURES.md](Documentation/MISSING_FEATURES.md). **High priority** if some songs or charts cannot be played correctly; **low priority** if it is optional content that blocks nothing.
- Untested changes: [Documentation/TO_VERIFY.md](Documentation/TO_VERIFY.md).

## Coding Style

- Parameterized storage keys are lambdas: `readonly MUSIC_STORAGE_KEY = (musicId: string) => \`MUSIC\_${musicId}\``.
- Expose enums and static helpers to templates through class fields: `readonly DanceType = DanceType`.
- Naming is enforced by ESLint (`@typescript-eslint/naming-convention`). Interfaces describing an external API are wrapped in an `eslint-disable` block for that rule.
- DTOs are classes, not interfaces: default values on fields, an optional constructor that parses raw input, a `static FromJSON()` that rebuilds nested instances, and `DeepClone()` when copies are needed.
- Keep the three layers: Firestore service (remote access) → cache service (localStorage + in-memory) → page. Pages never call Firestore directly when a cache service exists.
- Firestore service methods check authentication first, and let errors propagate.
- In production (`environment.production`), `SilenceConsole()` mutes everything except `console.error` and `productionConsole` (used by the toasts, and for messages meant for the end user).
- User feedback goes through the static helpers `AppComponent.PresentOkToast()` / `PresentWarningToast()` / `PresentErrorToast()`, shown by the page or component that triggered the action. Services throw; they only show a toast for work they start themselves (listeners, background tasks).
- State shared with templates uses Angular signals. Components are standalone; dependencies are injected with `inject()`, not through the constructor.

## Firebase

- Two projects: `dance-corp-dev` (`ng serve`, `tauri dev`, the `dev` build configuration, the `dev` branch and PR previews) and `dance-corp` (production, `master` only). Their config lives in `src/environments/`.
- Firestore rules and indexes are code: [website/firestore.rules](website/firestore.rules) and [website/firestore.indexes.json](website/firestore.indexes.json), deployed by the Deploy workflow. Never edit them in the Firebase console: the next deploy overwrites it.
- Rules duplicate some client checks (protected music fields): keep both sides in sync.
- Charts are stored in `musics/{id}/notes/{chartName}`, indexed by `musics/{id}.charts` (`{ [chartName]: creatorId }`). Creating or deleting a chart writes both in one batch, with `lastChartChange` naming the chart: the rules reject any other change. Only `MusicFirestoreService` knows this layout; the rest of the app uses `MusicDto.noteData`, rebuilt on read.
- [tools/copy-prod-to-dev.mjs](tools/copy-prod-to-dev.mjs) refreshes the dev catalog (`musics` with their charts, `metadata`) from prod. Never copy `users` to dev.

## Git

- Wiki: commit and push freely when updating it before a pull request to `dev`.

### Versioning

- The version in `package.json` is bumped by the CI: patch on each push to `dev` (`deploy.yml`), minor when a `dev` → `master` PR is opened (`release.yml`), and each `master` deploy is tagged `vX.Y.Z`.
- Never change the version by hand, except for a new major: a version changed in the pushed commits is kept as is.

### Before Committing

- Run `npm install` then `ionic serve`, and check that the build completes without errors.
- Run `ng lint` and fix every error.

### Before Opening a Pull Request to `dev`

- Run `ng test` (and `npm run test:rules` if `firestore.rules` changed).
- Check that the [wiki](https://github.com/Fx73/Dance-Corp/wiki) matches the changes of the branch (gameplay rules, chart format, architecture, setup, CI/CD). Also keep the feature status of [README.md](README.md) in sync.
- The wiki is a separate repository: `https://github.com/Fx73/Dance-Corp.wiki.git`. Clone it outside the project. A push publishes it immediately, without a pull request.
- In the wiki, link to repository files with absolute URLs on `master` (`https://github.com/Fx73/Dance-Corp/blob/master/...`), and to other wiki pages with `[[Page Name]]`. `_Sidebar.md` and `_Footer.md` are shown on every page.

## Tests

- Unit tests live in `tests/unit/`, mirroring `src/app/`, never next to the code. Chart files used by the tests go in `tests/unit/fixtures/charts/`.
- Game simulation tests live in `tests/simulation/`: they play whole games with the real `GameManager` on a fake clock. Gameplay changes (timing, judgment, score) come with a simulation.
- Firestore rules tests live in `tests/firestore/` and run against the emulator with `npm run test:rules` (needs Java 21). Any change to `firestore.rules` comes with its tests.
