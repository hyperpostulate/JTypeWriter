# JTypeWriter — agent notes

JavaFX 26 / Java 25 desktop text editor, single Maven module. Import root is
`org.mesutormanli.jtypewriter`.

**Supported platforms: Linux x64 and Windows x64 only.** macOS was removed from the product
(packaging, icons, CI matrix, tests and docs). Do not reintroduce `Darwin*` branches, `.dmg`,
`.icns`, `Contents/Resources` bundle paths or a `macos-latest` runner without an explicit
product decision — `package.sh`, `release-assets.sh` and `verify-artifacts.sh` reject unknown
platforms on purpose.

## Commands

- JDK 25 + Maven 3.8+ are hard requirements (`maven-enforcer-plugin` at `validate`, floor
  derived from `java.version`). There is deliberately no Maven wrapper — don't add one.
- `mvn clean test` — full suite (683 tests, no toolkit, no display needed). The number is a
  floor that moves with every card; don't treat it as a target.
- `mvn test -Dtest=FileServiceTest` / `-Dtest=FileServiceTest#methodName` — focused run.
- `mvn clean package` — tests + thin JAR + `jar-with-dependencies`, plus the classified
  JavaFX module jars copied to `target/javafx-modules` at `prepare-package`. The image ships
  the **thin** JAR; the fat JAR is only the standalone `java -jar` convenience artifact and
  bundles JavaFX natives from the build machine, so it runs only on the OS it was built on.
- `mvn clean javafx:run` — development launch.
- `./scripts/package.sh [--skip-build] [--installer]` — `jpackage` app image/installer into
  `releases/<os>/`; host-platform only, needs jpackage (+ fakeroot for `.deb` on Linux).
  The image is three parts: the thin JAR, a `jlink` runtime built from a measured module list
  (`RUNTIME_MODULES`), and the JavaFX jars bundled into `lib/javafx` and resolved as named
  modules. JavaFX is bundled rather than jlinked on purpose — `jlink` drops a modular jar's
  root-level `.so` files, so a linked JavaFX boots to a missing `libglassgtk3.so`. The
  directory is written by the script, not by jpackage's `--app-content`: that option
  copied the tree on Linux but dropped `legal/` on Windows, so the license vanished from
  the Windows installer. The image layout differs per platform too — `lib/app` +
  `lib/runtime` on Linux, `app/` + `runtime/` on Windows — so the assertions read
  `IMAGE_APP_DIR`/`IMAGE_RUNTIME_DIR` instead of hard-coding one spelling. The launcher's
  `--module-path` is spelled relative to `$APPDIR` (`$APPDIR/../javafx` on Linux,
  `$APPDIR/../lib/javafx` on Windows), never through `$ROOTDIR`: that macro comes from
  `imageRoot`, which the launcher only sets for a plain app image, so an installed `.deb`
  expanded it to nothing and died with `Module javafx.controls not found`. `smoke-appimage.sh`
  therefore launches the unpacked `.deb` payload with a `dpkg` stub when it has no root,
  which is what enters the launcher's installed-package branch.
- `./scripts/verify-artifacts.sh [--skip-build]` — fresh build then a byte-for-byte comparison
  of repo payload ↔ application image ↔ `.deb` payload (thin + fat jars, JavaFX modules,
  legal texts, jar entries), plus the image-layout assertions (jlink runtime, no
  `jdk.compiler`, `lib/javafx` present).
- `./scripts/smoke-appimage.sh [--skip-build] [--skip-deb]` — starts the packaged app (Xvfb +
  `xwininfo` on Linux, "launcher stays alive" on Windows) and, on Linux with root or
  passwordless sudo, installs, launches and purges the `.deb`. Skips the install half with a
  note when neither is available.
- CI runs `mvn -B package` then `scripts/package.sh --skip-build --installer`, then re-runs
  the suite under `tr-TR` and `de-DE`. `generate-icons.py --check` runs before the build on
  both legs and `verify-artifacts.sh --skip-build` after packaging on the Linux leg; those two
  are pinned by `CiGatesTest`, so moving or dropping a gate fails the suite. A separate `smoke`
  job downloads the uploaded artifact and runs `smoke-appimage.sh --skip-build` on both legs —
  it is pinned there too, including its `needs: verify` dependency and `--skip-build`.
- All of that lives in one reusable workflow, `.github/workflows/verify-build.yml`
  (`on: workflow_call`); `maven.yml` and `release.yml` both call it, and the release passes its
  version so the same job also stages the normalised `dist/` assets. Never give the release
  build its own step list: that is how it came to publish artifacts the branch gates had never
  looked at. `CiGatesTest` pins both callers, the release call's emptiness of `mvn`/`package.sh`,
  and that staging stays inside the verify job (a downloaded artifact loses the executable bits
  the portable `.tar.gz` needs).

Run Maven from the repo root: several tests read `src/`, `docs/` and `.github/` through
relative paths and fail if Surefire's CWD is elsewhere.

There is no lint, formatter or typecheck plugin (no Checkstyle/Spotless, by design). The test
suite is the gate, and it enforces several non-code invariants below.

## Git

- **The agent commits; the user pushes.** Finish a unit of work with a local commit and stop
  there — never `git push`, never add or change a remote, and don't ask whether to push: the
  push is the user's call and happens on their schedule, not yours.
- One self-contained change per commit, with a body that explains *why* and carries the
  evidence: the commands that were run and what they reported.
- Leave the tree clean after committing; `target/`, `releases/` and `scripts/__pycache__/` are
  generated and never belong in a commit.

## Invariants enforced by tests (not by plugins)

- Every `.java` file under `src/` begins with the SPDX block at byte 0, before `package`:
  `/*`, ` * SPDX-License-Identifier: Apache-2.0`, ` * Copyright (c) 2026 Mesut ORMANLI`, ` */`
  (`LicenseHeaderTest`). The canonical icon SVG must declare the same.
- i18n: all six bundles must have the **identical key set**, and every key must be both
  present in the bundles and referenced from `Messages.java` — missing *and* dead keys fail
  (`MessagesTest`). Adding a string means six `messages*.properties` edits plus a `Messages`
  accessor.
- `THIRD-PARTY-NOTICES` must name every bundled component with its real SPDX id, stay LF-only
  within 100 columns, contain no zero-width spaces, and be byte-identical to the copy packed
  into `target/classes/META-INF`. After editing it, re-run tests (a stale build output fails).
- `docs/release-notes-template.md` must stay bilingual (Türkçe section before English), use
  `@VERSION@`/`@TAG@`, contain no literal semver, and repeat the same verification commands in
  both halves. Both halves also carry `@COMMITS@`, filled from the commit **subjects** between
  the previous tag and this one (newest first, merge commits excluded, bodies never pasted), and
  that list sits directly under the opening paragraph, above the platform notes. `release.yml`
  fails the release if either half is gone.
- Every `actions/upload-artifact` step in the workflows needs `retention-days` (max 7).
- No test may start a JavaFX toolkit. Keep new UI logic testable without one.

## Architecture

- Manual dependency injection, no framework. `AppGraph` is the composition root: public final
  fields where **declaration order is dependency order**; cross-component listeners are wired
  in its constructor. Don't reorder or construct these components elsewhere.
- `JTypeWriterApp` is deliberately *not* an `Application` subclass (keeps the JDK launcher
  happy with JavaFX on the classpath). `FxApplication` bridges the JavaFX lifecycle.
- `fxml/main.fxml` is only an empty `BorderPane`; every widget is built in Java. `MainController`
  is supplied through a `controllerFactory`.
- Strong house convention: pull decisions, geometry, parsing and state out of JavaFX classes
  into pure/headless static methods or model objects (`YoloPolicy`, `StatsBarModel`,
  `ToolbarFit`, `ExitDisposition`, `AutosaveHealth`, `DialogSizing`, `ShortcutRows`,
  `TextCodec`), then unit-test those. Follow it instead of testing nodes.
- `service/` is JavaFX-free; user-facing `FileChooser`/`Alert` work is isolated in
  `DialogService`, which tests mock. `FileService` also owns unsaved-change flow.
- `print/` is the rendering half of printing and PDF export and is JavaFX-free except for
  `Printing`, which needs `PrinterJob`. `DocumentLayout` is the single pagination model both
  outputs share — never teach one of them to break lines itself. Output is deliberately
  **fixed**: the bundled `DejaVu Sans Mono` at 12 pt, black on white, with no theme, text
  colour or font-size input. `PdfExport` writes the PDF by hand (no library, no new
  dependency) and must stay byte-deterministic: no `/ID`, no timestamp, no hash-ordered
  output. Both commands go through `FileService.savedDocumentAsync`, which refuses to run
  on unsaved text and reads the result back **from the `.txt` file** — the saved file is the
  single source of truth, so never render `EditorArea`'s buffer or `getCurrentContent()`.
- The update check is the product's only network call and it is user-initiated: `Help → Check for
  updates` (`UpdateService`) is reachable from nothing else - no startup check, no timer, no
  background poll - and it carries no document, file name or preference. The decision is pure
  (`UpdateCheck.versionOf`/`evaluate` over the tag GitHub redirects `/releases/latest` to) and
  lives outside the networking class; `VersionOrder` is the one definition of "newer", shared
  with the settings-schema migration. Never add a second `Alert` outside `DialogService` for
  these dialogs, and keep the READMEs' privacy wording in step with what the request actually
  sends.
- Never call `java.awt.Desktop` on the FX application thread. On Linux `browse`/`mail` enter the
  native GTK call `gnome_url_show` holding the AWT lock, and that call only completes while the
  GTK main loop keeps turning — which is the FX thread itself — so it deadlocks the window
  permanently rather than being slow. Everything goes through `ui/SystemBrowser`, which runs it on
  a daemon thread and delivers only the result through an injected dispatcher;
  `SystemBrowserTest` fails if a second call site appears.
- Concurrency/state where it matters: `FileService` listeners live in a `CopyOnWriteArrayList`;
  enum-based state models (`ExitDisposition`, `AutosaveHealth.Problem`) encode exit/autosave
  rules. Read a class Javadoc before changing its policy — data-safety semantics (atomic
  saves, rotating backups, encoding-stable round trips, no lossy `?` replacement) are deliberate.
- Javadoc style is dense and rationale-driven (HTML `<p>`/`<ul>`, `{@link}`, "why not X"), no
  `@author`. Match it rather than adding one-line comments.

## Localization

- Locales: EN (base), TR, DE, FR, IT, ES. Bundle lookup deliberately disables system-locale
  fallback and uses `Locale.ROOT` (also avoids the Turkish dotless-i trap).
- Never rely on the default locale or locale-dependent formatting in app code or tests; tests
  save/restore `Locale.setDefault` and CI proves it under TR and DE system locales.
- Native language names are Java constants in `Language`, not bundle keys.

## Testing conventions

- JUnit Jupiter 6, package-private test classes/methods, no `@DisplayName`, no `@Nested` or
  `@ParameterizedTest`. Names are long lowerCamelCase sentences describing the invariant.
- `@TempDir`, `Assumptions` for POSIX/root-only cases, Mockito only for isolating
  `Messages`/`DialogService`. Tests must never touch the real `~/.jtypewriter`; pass explicit
  paths or `-Duser.home=<temp>`.
- `ProcessCrashRecoveryTest` is Linux-only: it spawns child JVMs via `CrashHarness` and
  `destroyForcibly()`. Run it alone when diagnosing; it is the slowest test.

## Housekeeping

- Version has one source: `pom.xml`. Release tag must be `v<version>`; `package.sh` rejects
  versions jpackage cannot use (`0.x`, `-SNAPSHOT`). At runtime the value arrives through a
  filtered resource (`src/main/version/…/version.properties`, written at `process-resources`),
  never a hard-coded constant: Maven's own `pom.properties` is written at `package` into the
  archive only, so a program running from `target/classes` (`mvn javafx:run`, the IDE, tests)
  found no version and About said "dev". `AppVersionTest` fails if the resource is missing or
  disagrees with `pom.xml`. The settings schema version **is** this same number; don't
  introduce a second counter.
- Icons have one source: `src/main/resources/icons/jtypewriter.svg`.
  `scripts/generate-icons.py` regenerates the PNG/ICO set plus `icons.manifest` (needs
  ImageMagick 7 `magick` or 6 `convert`). `--check` compares hashes against that manifest and
  needs no ImageMagick — it never re-rasterises, because the bytes a renderer produces are not
  portable across builds. `--render` is the machine-local pixel comparison; run it after
  regenerating. A hand-edited asset, an edited SVG or an extra PNG in that directory fails
  `--check`.
- The UI chrome font has one source: `src/main/resources/fonts/` (DejaVu Sans Condensed,
  Regular + Bold, unmodified). `ui/AppFonts` is the only place that names the family, the
  resource paths and the AWT metrics provider; `FxApplication` registers the same files with
  JavaFX and `base.css` names the family, so what `ToolbarFit` measures and what the scene
  renders are the same bytes. Never fall back to a system alias (`SansSerif` was a host
  mapping, which made the toolbar's fit decision runner-dependent). Provenance and hashes live
  in `fonts/PROVENANCE.md`, the licence in `legal/Bitstream-Vera.txt`, and
  `package.sh`/`verify-artifacts.sh` require that text in the image, the jar and the `.deb`.
- The README's screenshot has one source: `scripts/capture-hero-gif.sh`, which records the
  **packaged** image (so run `package.sh` first) under Xvfb + xfwm4 with a throwaway
  `user.home`, and writes `docs/media/hero-<language>.gif` for all six languages (10 s, 900 px,
  dark theme, the same paragraph translated, each in that language's own toolbar). Its `en`/`tr`
  clips are what the READMEs show; the site switches between all six. Never hand-record a
  replacement, never put document media
  under `src/main/resources` (it is packed into the jar and `generate-icons.py --check` rejects
  stray images), and never add a GIF to `icons.manifest`: encoder output is not byte-stable.
  `ReadmeMediaTest` pins the links, the per-language pairing, `alt` text, position above the
  feature list and the size budget.
- The end-user introduction lives in `site/` (plain HTML, CSS and one script; no build step) and
  is published by `.github/workflows/pages.yml` through a Pages **artifact**, never a branch:
  `gh-pages` belongs to `scripts/publish-test-badge.sh`, and two publishers on one branch delete
  each other's work. Pages must be enabled once by hand (Settings → Pages → Source: *GitHub
  Actions*): nothing in the repository can do that, and until it is switched on the deploy job
  fails on its first run.
  Every sentence is authored once per language in the markup (`data-en` through `data-it`, the
  same six the bundles carry) so the page still reads without JavaScript, and the deploy job
  copies `docs/media/hero-*.gif` in at build time — `site/assets/` is generated and ignored.
  Every language has its own recording, and the page shows `hero-<language>.gif` for the
  selected one; `app.js` keeps an English fallback only for a language added to the switch
  before its clip is captured. The page names no version:
  its only download action is `/releases/latest`, the same address the in-app update check
  reads. `SitePageTest` pins the per-language parity, the dropdown's order, the absence of any
  non-GitHub resource or link, and the copy-not-commit rule.
- The page's footer prints the About card's four legal sentences — `aboutCopyright`,
  the author's `mailto:`, `aboutLicense`, `aboutWarranty`, in that order — instead of a
  hand-written licence line, and the source-code link sits inside the licence line because that
  is what the sentence points at. The strings come from the bundles, not from a second copy:
  `SitePageTest.theFooterPrintsTheAboutCardsLegalSentences` compares them per language, so
  rewording one side fails until the other follows. The `mailto:` is the only non-GitHub link on
  the page, and the footer's lines are flex rows rather than inline text with `·` separators —
  a separator span was left orphaned at the end of a line when the address wrapped on a phone.
- The welcome and About cards' opening lines have one source: the page's first two paragraphs.
  `.tagline` is `appTagline` and `.lede` is `appTaglineDetail`, drawn as two labels so the second
  sentence starts on its own line — two keys rather than one string split on a full stop, because
  where a sentence ends is not something the layout can guess in six languages.
  `SitePageTest.theCardsOpeningLinesAreThePagesOpeningParagraphs` compares both keys against the
  markup for every language, so a rewritten sentence moves every surface or fails. The detail line
  is long enough to wrap in every language, and `OverlayCard.wrappedLabel` pins both labels to
  `USE_PREF_SIZE` height — the scroll pane's `fitToHeight` otherwise squeezes a wrapped label back
  to one ellipsised line (`DialogSizingTest.theSharedTaglineMayGrowToItsWrappedHeight`).
- `releases/` and `target/` are generated — never hand-edit or commit them.
- Docs are bilingual: update `README.md` and `README-TR.md` (and release notes) together.
- `.gitattributes` forces LF for text (CRLF only for `.bat/.cmd/.ps1`); keep new text files LF.
