# Sparrow Player — Standing Agent Rules (`AGENTS.md`)

This repository builds **Sparrow Player** (Android TV IPTV app — Kotlin, Leanback, Room, Media3) for Hisense U8K (75", 960×540 dp) and Chromecast with Google TV HD (low-RAM 1080p).

GitHub Actions (`.github/workflows/build.yml`) automatically picks the highest-`versionCode` `SparrowPlayer-v*.zip` in the repo root, runs `gradle testDebugUnitTest` and `gradle assembleDebug`, and publishes `SparrowPlayer.apk` to the `latest` release.

## Standing Rules (Never Break)

1. **Read Project State First:** Unpack the active `SparrowPlayer-v*.zip` and read `docs/NEXT_STEPS.md` (including Open Tracker), `docs/SPARROW_ROADMAP.md`, the latest `docs/NEXT_CHAT_*.md`, and `docs/STAGE1_PLAN.md` (when relevant) before making any changes.
2. **Fix `E` Items First:** If any item on the previous TV checklist came back `E` (error), fix **only** the `E` items in the next version — never mix bug fixes and new features.
3. **One Feature Per Version:** Keep every release tightly scoped to one focused feature (or `E` fix-first batch).
4. **Bump Version Every Release:** Always increment both `versionName` and `versionCode` in `SparrowPlayer/app/build.gradle.kts`.
5. **Never Change Visual Sizes Unasked:** Never change poster sizes (`PosterSize.FRACTION = 0.17f`), card sizes, grid column counts (`span`), or heading text sizes unless the owner explicitly asks.
6. **Upgrade & Signing Safety:**
   - **Never modify `app/sparrow-signing.jks`**, its alias, or its passwords.
   - **Never wipe or destructively migrate the Room database (`sparrow.db`)** — every APK must install cleanly over the previous version with all logins, profiles, playlists, and customizations intact.
   - Run `python3 tools/upgrade_check.py <previous.zip> .` before packaging.
7. **Media3 Version Sync:** If `val media3` in `app/build.gradle.kts` ever changes, keep `.github/workflows/build.yml` and `.github/workflows/build-ffmpeg.yml` in sync.
8. **Canadian English:** Use Canadian English for all in-app text (e.g., *Favourite*, *Colour*, *Optimise*).
9. **Theme Contrast:** Never hardcode white text on `Theme.accent` (some stock themes use white/light accents); always pair `Theme.accent` with `Theme.onAccent` and `Theme.surface`/`Theme.surface2` with `Theme.text`/`Theme.textDim`.
10. **Unit Tests & Verification:**
    - Put pure logic in JVM-testable classes under `app/src/main/java/com/sparrow/player/data/` with JUnit tests under `app/src/test/...`.
    - Run `tools/kt_balance.py`, `tools/kt_static_check.py`, `tools/theme_check.py`, `tools/search_check.py`, `tools/nav_model_test.py`, `tools/rows_check.py`, `tools/logic_check.py`, and `tools/upgrade_check.py`.
    - Package `SparrowPlayer-v<major>_<minor>_<patch>.zip` (top-level folder `SparrowPlayer/`), push to GitHub, and verify GitHub Actions `testDebugUnitTest` and `assembleDebug` both pass cleanly.
    - State plainly what was run and what could not be run (e.g., on-TV hardware tests).
11. **Keep Docs Reconciled Every Release:** Update `docs/NEXT_STEPS.md` (reconciling Open Tracker), `docs/SPARROW_ROADMAP.md`, `docs/STAGE1_PLAN.md` (when relevant), `docs/TV_TEST_CHECKLIST.md`, `docs/TV_TEST_CHECKLIST_<major>_<minor>_<patch>.md`, `docs/NEXT_CHAT_<major>_<minor>_<patch>.md`, and `docs/NEXT_UPDATE_REQUEST.md`.
12. **Plain-English Communication:** Explain changes, trade-offs, and TV checklists in clear everyday TV-remote terms (known remote quirk: Media Previous = the Rewind button on the owner's ftg remote).
13. **Release ZIP Easily Findable at the End:** Always end every release response with a dedicated, clearly labeled **`### 📦 Release ZIP & APK Download`** section at the very bottom containing the direct GitHub download link to `SparrowPlayer-v<major>_<minor>_<patch>.zip`, the clickable workspace file link, and the GitHub `latest` release APK link.
