# Patched Android Apps

Automated, non-root patched APK builds for four Android apps. Builds are signed with this repository's persistent signing key and published together in one GitHub release.

## Available apps

| App | Patch provider | Notes |
|---|---|---|
| YouTube | [Morphe](https://github.com/MorpheApp/morphe-patches) | Requires [MicroG RE](https://github.com/MorpheApp/MicroG-RE) for non-root use |
| Reddit | [Morphe](https://github.com/MorpheApp/morphe-patches) | ARM64 build |
| Google Photos | [Morphe community patches](https://github.com/rushiranpise/morphe-patches) | Requires [MicroG RE](https://github.com/MorpheApp/MicroG-RE) where applicable |
| Instagram | [HushGram](https://github.com/SysAdminDoc/HushGram) | Paid/Plus feature-unlock patches are excluded |

## Download

Get the latest combined release from **[Releases](https://github.com/sodalime0509/Revanced-And-Revanced-Extended-Non-Root/releases/tag/combined)**. The release contains the APKs and `build-manifest.json`, which records the app version, patch source, patch version, and build channel.

Install the APK that matches your device. Reddit and Instagram are built for ARM64; YouTube and Google Photos use universal variants where available. These are modified third-party APKs, not official releases from the app publishers.

## Build automation

The GitHub Actions workflow checks app and patch versions on its schedule (every six hours) and when the workflow file is updated. Scheduled runs build and publish only when an app version or patch source changes.

### Manually run a complete build

A manual run is an explicit rebuild request. **It always builds all four apps, even when the version checks report no changes.** It does not stop after the checks.

1. Open the [Actions page](https://github.com/sodalime0509/Revanced-And-Revanced-Extended-Non-Root/actions).
2. Select **Automatic patched APK updates**.
3. Choose **Run workflow** on the `main` branch.
4. Start the run and follow the four app build jobs.
5. After all four builds succeed, the workflow publishes or updates the single `combined` release.

If a build fails, the combined release is not published with a partial set of APKs. A manual run does not bypass APK compatibility checks, patch failures, signing, or signature verification.

## Version and signing safeguards

- The workflow uses Morphe's normal compatibility checks; patches that are not compatible with the selected APK version are skipped.
- Experimental builds can continue past individual patch failures, while refusing to publish an APK if no patches were applied.
- The workflow will not replace a previously built app with an older app version. If it cannot obtain a compatible version at least as new as the previous build, that app's build fails rather than downgrading.
- All APKs are signed with the repository's persistent signing key and verified before release.

## Sources and licensing

This repository automates downloads and patching; it does not own the original apps or patch projects. All trademarks, app code, patches, and licenses belong to their respective owners. Review the [Morphe](https://github.com/MorpheApp), [Google Photos patch provider](https://github.com/rushiranpise/morphe-patches), and [HushGram](https://github.com/SysAdminDoc/HushGram) project pages for their licenses and notices. Use modified apps at your own discretion.
