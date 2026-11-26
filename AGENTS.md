# OpenGym fork development

## Upstream and branches

- `origin` is `https://github.com/Steve-Data/openGym.git`. `upstream` is `https://github.com/DuarteSantos8/openGym.git`.
- Keep local and fork `main` as mirrors of `upstream/main`. Fetch upstream tags and advance `main` with `git merge --ff-only upstream/main`. Push the updated mirror to `origin/main`.
- Keep this file and fork patches on `custom/main` in small, focused commits. Use a separate branch for each enhancement so it can be reviewed, tested, and dropped independently. Integrate new upstream versions there after checking for overlapping changes.
- Follow upstream conventions and reuse existing settings, workout completion, and timer logic. Keep each diff limited to the requested behavior and avoid unrelated refactoring.

## Android baseline and verification

- Build an unmodified Android APK from a recorded upstream release tag or commit before changing app code. Record the commit, JDK and SDK versions, Gradle task and APK path. Verify the APK and check that tracked files are clean after the build.
- Rebuild after each upstream update or feature change. Start smoke tests on an emulator or dedicated test device with sample data.
- Keep the official Android installation and its data intact. Never uninstall, clear storage, or replace the official app to test a fork build. Before testing on Steve's hardware, verify the intended package IDs and signing setup, export a full JSON backup, and confirm the test approach with Steve.
- Keep signing keys, local SDK paths, build artifacts and workout exports out of Git.

## Feature scope

- Make the early workout completion prompt optional, with existing behavior as the default. Reuse the existing workout completion and save paths.
- Check the upstream Wear OS countdown on the Galaxy Watch before writing watch code. If a gap remains, reuse the upstream watch integration and the phone's existing rest timer state.
