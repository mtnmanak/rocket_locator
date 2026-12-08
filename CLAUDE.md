# GPS Rocket Locator '26

Android app (Kotlin, Jetpack Compose) that receives NMEA GPS telemetry from model-rocket trackers over Bluetooth and guides the user to the landed rocket. GPL-3.0. Homage to Brune Studios' defunct "GPS Rocket Locator" (2013–2020), rebuilt clean-room.

> ## 🎫 Feedback / issue tracking — this repo keeps its OWN Issues tab
>
> Unlike the four browser tools, this app does **not** route into the central tracker. Its
> own Issues tab is its front door, and that is deliberate — see `docs/feedback-tracker.md`
> for why, and for the standing UI rulings if you build a feedback affordance in the app.
>
> **Keep Issues enabled here.** It is the one deliberate exception to the "disable Issues"
> rule that applies to every other tool repo.

## Read first

- `docs/build-plan.md` — locked decisions, architecture, phase roadmap and where we are in it
- `docs/research-findings.md` — original-app teardown, hardware protocols (verified), prior art
- `docs/bench-test-protocol.md` — hardware validation procedure
- `CHANGELOG.md` — beta versioning is `0.NN` with `versionCode = NN` until 1.0

## Hard rules

- **Clean-room GPL-3.0**: NEVER copy code from `fantasiiio/RocketLocator` (the original app — unlicensed) or `bdureau/SimpleModelTracker` (unlicensed). They are reference/spec only. `bdureau/BearConsole2` is GPL-3.0 and may be adapted with attribution.
- **`:core` stays pure Kotlin** — no Android imports, no coroutines, no file IO. It is unit-tested and KMP-ready.
- **NMEA parsing never throws** on any input; a no-fix sentence never moves the rocket position; the map/UI must degrade gracefully — a data problem must never crash a recovery in the field.
- The repository's DISCONNECTED connection state is terminal-only; retry backoff reads as CONNECTING. `TrackingService` relies on this.

## Delegates (agy and Codex)

The standard is `C:\Dropbox\machine-setup\delegates\README.md` (commands, models, modes, exit codes, traps); this
block only adds what is particular to this repo. Use Codex and agy wherever they can do the work, to save Claude
tokens (Eric, 2026-10-28; suspended only when he says so in the session); Claude keeps the judgement and runs every gate itself.

- Codex: `node C:\Dropbox\machine-setup\delegates\codex-run.mjs <ask|review|claims|write> --cwd <dir> --out <result.json> --prompt-file <brief>`
  (the kit's default model and effort, Standard tier; read-only unless `write`; `--schema` for verdict lanes).
- agy: `node C:\Dropbox\machine-setup\delegates\agy-run.mjs <ask|review|claims|edit> --cwd <dir> --out <result.json> --prompt-file <brief>`
  (the kit's default model, quota fallbacks automatic; the routine second reviewer on every review and claim check).
- This repo: agy agent `reviewer` (the default for ask/review/claims; no --agent); agy edit lanes: no (Eric, 2026-11-13);
  Codex write lanes: in worktrees under `C:\git\rl-wt\<lane>`; at most 2 agy lanes at once, and none during a Gradle build;
  never two Gradle builds at once (Claude's gates included).
- Worktrees: AGENTS.md and GEMINI.md are tracked, so a worktree has them; pass uncommitted inputs with `--input`. Gradle
  there needs its own gitignored `local.properties` (`sdk.dir=` the profile's `repos.rocket_locator.androidSdk`, forward
  slashes; never a signing file): write it, then re-run `delegate-settings.mjs --apply` with Eric's OK, or agy refuses
  the worktree (exit 4). Claude runs the Gradle gates there; remove the worktree with Eric's OK.
- agy never reads or writes the paths in `.claude/agy-denies.json` (`local.properties`, `keystore.properties`, `.env`,
  `.env.local`). Signing values come from the `SIGNING_*` user environment variables; no delegate is ever asked to read them.
- A read-only lane (ask, review, claims) cannot write files: its reply is the whole report; only a write/edit lane
  gives a short reply and names its report file. Never ask a finder for a short reply.
- Delegates never commit, push or deploy, and never hand work on; a write is verified by a second, fresh thread;
  after a Codex write check non-ASCII text and line endings; bulk input goes as files.
- Exit 11 = this CLI version failed validation on this machine: fall back (the other delegate, then Claude; a retry
  helps only after Eric clears it); tell Eric once, by phone push when the session can.
- **Delegates read `AGENTS.md`, not this file** (agy also reads `GEMINI.md`): the hard rules, invariants, gates and report
  format. Name any CLAUDE.md section a task needs in its brief. Keep AGENTS.md's shared part (before the CODEX-ONLY marker)
  ≤ 23,500 bytes and GEMINI.md ≤ 24,000 bytes; Gemini doesn't load past 24,000.
- `docs/AUDIT_PROMPT.md` applies this block to the full engineering audit.

## Modules

- `:core` — NMEA parser, geodesy, `FlightTracker` state machine, flight simulator
- `:transport` — `NmeaSource` flow abstraction: `ClassicSppSource` (HC-06/SPP), `BleUartSource` (FFE0/FFE1), `SimulatorSource`
- `:app` — Compose UI, `TelemetryRepository` (process-wide pipeline, owned by Application), `TrackingService` (connectedDevice foreground service)

## Target hardware

Eggfinder RX/LCD and Missile Works T3/RTx: NMEA over HC-06 Bluetooth Classic SPP, 9600 8N1, PIN 1234. HM-10/BT-04-style BLE modules: UART service FFE0, characteristic FFE1, 20-byte notification fragments. Featherweight: proprietary BLE, deferred post-1.0. Eggtimer LR series (LoRa, replacing Hope RF from ~end 2026): phone link unknown until the LCD-LR ships; support both generations (see `docs/research-findings.md` §2).

## Build

Requires JDK 17 + Android SDK ~~35~~ platform 37. Paths come from the machine profile (`~/.machine/machine.json`): export
`JAVA_HOME` from `jdk17` (agent shells have none); the SDK is `repos.rocket_locator.androidSdk`, and `local.properties`
(`sdk.dir=...`, forward slashes) is generated from it by `/arrive` (machine-setup `SCHEMA.md` "Materialize"), or by hand.

```
./gradlew :core:test :transport:test :app:testDebugUnitTest   # unit tests (~~208+~~ ~~354+~~ 390+, must stay green)
./gradlew :app:assembleDebug           # debug APK
```
CI also runs ktlint 1.8.0 and detekt 1.23.8 via checksum-verified CLIs; `config/detekt/baseline.xml` holds 72 entries covering the 101 pre-existing findings.
Locally, run the same jars from the profile's `repos.rocket_locator.lintJars` folder with CI's arguments (`.github/workflows/ci.yml`).
Gradle verifies every downloaded artifact against `gradle/verification-metadata.xml` (SHA-256); after changing a dependency, run
`./gradlew --no-configuration-cache --write-verification-metadata sha256 build :app:assembleRelease help` **with an empty
`GRADLE_USER_HOME`** (a warm cache skips parent POMs/BOMs, which then fail on CI) and review the new hashes; AAPT2 is
per-OS, so keep its `linux`, `osx` and `windows` jars recorded
(Dependabot PRs get this automatically from `.github/workflows/dependabot-verification.yml`).

Windows dev note: files created on Windows lack the executable bit — any new shell script needs `git update-index --chmod=+x <file>`.

## Releases

`git tag v0.NN && git push origin v0.NN` → CI tests, builds, signs, publishes a GitHub Release with asset `rocket-locator-26.apk` (stable name — the website download button depends on it). Signing uses GitHub secrets; the keystore itself lives outside the repo and must never be committed (`.gitignore` covers it). Local release signing: on the desktop, user environment variables
`SIGNING_STORE_FILE` (a plain `C:/...` path, not the `.properties`-escaped `C\:` form), `SIGNING_STORE_PASSWORD`,
`SIGNING_KEY_ALIAS` and `SIGNING_KEY_PASSWORD` (`app/build.gradle.kts` falls back to them). An agent shell started
before they were set doesn't see them, so read them per process without printing them. A repo-root `keystore.properties`
(machine-local, gitignored) is still supported and takes precedence, but is unused since 2026-11-12: a folder move set it
aside each time. The laptop has no key; its release builds are unsigned.

Website: https://www.mountainmanrockets.com/rocket_locator/ — source of truth is
`site/deploy/index.html`, currently served from a hand-uploaded WordPress
subfolder. **That subfolder is END-OF-LIFE**: mountainmanrockets.com is being
replatformed (Astro on Cloudflare Pages, repo `mountainmanrockets`), WordPress
dies at DNS cutover, and the new site 301s `/rocket_locator/` to its
`/online_tools/` page, where the app has an ALPHA tile. So: do NOT spend effort
on the WP copy beyond emergencies, and do NOT re-upload there as a matter of
course. The promo page's future home (a real page on the new site, or GitHub as
the canonical landing) is an open decision — raise it with Eric before
redesigning `site/deploy/`. The APK download button's contract is unchanged:
the GitHub Release asset name `rocket-locator-26.apk` must stay stable.
