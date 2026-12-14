# OpenGym fork development

## Upstream and branches

- `origin` is `https://github.com/Steve-Data/openGym.git`. `upstream` is `https://github.com/DuarteSantos8/openGym.git`.
- Keep local and fork `main` at the latest stable release on `upstream/main`. Use `git merge --ff-only <verified-stable-tag>` and `git push origin main`. Use the branch tip only when it matches the release.
- Keep this file and fork patches on `custom/main` in small, focused commits. Use a separate branch for each enhancement so it can be reviewed, tested, and dropped independently. Integrate new upstream versions there after checking for overlapping changes.
- Follow upstream conventions and reuse existing settings, workout completion, and timer logic. Keep each diff limited to the requested behavior and avoid unrelated refactoring.

## Android baseline and verification

- Build an unmodified Android APK from a recorded upstream release tag or commit before changing app code. Record the commit, JDK and SDK versions, Gradle task and APK path. Verify the APK and check that tracked files are clean after the build.
- Rebuild after each upstream update or feature change. Start smoke tests on an emulator or dedicated test device with sample data.
- Keep the official Android installation and its data intact. Never uninstall, clear storage, or replace the official app to test a fork build. Before testing on Steve's hardware, verify the intended package IDs and signing setup, export a full JSON backup, and confirm the test approach with Steve.
- Keep signing keys, local SDK paths, build artifacts and workout exports out of Git.

## Stable updates and rollback

1. Fetch both remotes and upstream tags. Check GitHub Releases for the latest published stable tag, read its changelog and compare it with the deployed web, API and MCP versions. Verify the tag is on upstream/main and descends from both mirrors. Stop on divergence. Fast-forward main to the tag and push only main. Leave post-release commits upstream.
2. Record the old custom and deployment commits, package ID, signing certificate fingerprint and version code. Inventory local feature branches as well as origin/custom/main. Review changes to settings, workout completion, watch pairing, profile merge, backup and MCP schemas. Build and verify the clean tag first.
3. Create a temporary codex/integrate-<version> from custom/main. Include pending approved patches separately. Merge the stable tag with --no-ff. Preserve tests from both sides, inspect the diff against the tag and keep new features out of the merge. Only promote after review and approval.
4. Install locked dependencies in frontend, api and mcp. Run the workout and settings tests (prompt absent, enabled and disabled again, manual finish), backup/restore, legacy and conflicting sync, API and MCP tests including scoped HTTP and revision checks. Use LF checkouts and rerun platform-specific failures on Linux before release. Use throwaway profiles on the deployed and candidate tags to check plain and compressed sync, old data after restart, stale writes and note preservation.
5. Build mobile assets with VITE_MOBILE=1, check the season clock, stage catalogue media, sync Capacitor Android and check the mobile bundle. Run :app:assembleSideloadDebug and verify the APK with apksigner and aapt. Save hashes and logs outside Git. Smoke test the .test package on an isolated emulator with sample data. A debug build is not a distribution key. Check the installed identity and signer before any upgrade. Keep a durable private key backed up separately and increase version codes.
6. Before deployment, pause writes, export full JSON and retain a consistent server data snapshot including media, secrets and configuration, previous image digests and the last working APK. Rehearse recovery on a copy. Require explicit approval for hardware, deployment and production writes.
7. To reject a candidate, switch back to the original branch. Keep main on the stable tag. After promotion, revert the integration merge with git revert -m 1 on a review branch, accounting for any separately merged patches. For a deployed rollback, stop sync, preserve newer data, restore matching web/API/MCP images and if necessary the matching snapshot in isolation. Reconcile later edits before reconnecting. Android may refuse downgrades. Rebuild the previous code with the same ID and signer and a higher version code, test import on a copy, then verify logs, plans, settings, sync and MCP. Never uninstall or clear storage as a rollback shortcut.

## openGym Forge packaging

- The installed fork uses `ch.duartesantos.opengym.test` on both devices. Keep this ID even on non-debuggable builds. Verify the SHA-256 certificate fingerprint against the archived installed APK before each release. The fork key is distinct from the workstation's default debug key. Never regenerate it or use the default key for deployment.
- After the mobile bundle and baseline checks, from `frontend/android` run `./gradlew -I ../../scripts/android/forge.init.gradle :app:assembleSideloadRelease :wear:assembleRelease`. The opt-in overlay supplies the Forge labels and package suffix. Normal upstream build tasks without the overlay keep their upstream identities.
- Sign the aligned unsigned releases with the existing fork key using `apksigner` outside Git. Check both APKs with `apksigner verify --print-certs` and `aapt dump badging`. Require matching signers and IDs, the Forge label, no debuggable flag and increasing codes on each device. Test upgrades and rollback on an isolated emulator first. Distribute the phone and watch APKs separately. Skip the upstream APK updater on the fork.
- A rollback build consumes a higher version code. Check the installed code again before returning to a later release. Release builds disable `run-as`, so verify an in-app JSON export and any media backup before future upgrades.

## Feature scope

- Make the last-set workout completion prompt optional and off by default. Reuse the existing workout completion and save paths.
- Check the upstream Wear OS countdown on the Galaxy Watch before writing watch code. If a gap remains, reuse the upstream watch integration and the phone's existing rest timer state.
