# CI/CD plan

v1 is implemented with native GitHub Actions. Pull requests to `main` run lint, types, Jest, an Android debug build, and an iOS simulator build. A push to `main`, or a manual run, also uploads an unsigned Android App Bundle and an unsigned iOS archive.

This repo is a bare React Native 0.88.1 app (not Expo), with Node 22, Android `minSdk` 24 / `compileSdk` 37, and bundle id `com.deploymentapp` on both platforms. Release builds stay unsigned until an upload keystore and Apple credentials exist.

The useful split is: **pull requests prove the app compiles, merges to `main` produce installable binaries.** Store upload comes after that, and only if you want it.

```mermaid
flowchart LR
  PR["PR opened or updated against main"] --> Checks["Lint, types, Jest"]
  PR --> AndDebug["Android debug APK on Ubuntu"]
  PR --> IosSim["iOS simulator build on macOS, signing off"]
  Merge["Push to main after merge"] --> Checks
  Merge --> AndRel["Unsigned Android AAB"]
  Merge --> IosIpa["Unsigned iOS archive"]
  AndRel --> Artifact["GitHub Actions artifacts"]
  IosIpa --> Artifact
  Tag["Tag or manual run"] --> Stores["Play Internal and TestFlight"]
```

## What each event should do

| Event | Trigger | What runs | Secrets |
| --- | --- | --- | --- |
| PR to `main` | `pull_request` to `main` | Lint, TypeScript, Jest, Android `assembleDebug`, iOS simulator build | None. Fork PRs on a public repo cannot read secrets, so this job must stay unsigned. |
| Merge into `main` | `push` to `main` | Same checks, plus a release Android App Bundle and an iOS archive | None in v1. Both release builds are unsigned. |
| Rebuild by hand | `workflow_dispatch` | Pick Android, iOS, or both | Same as merge |
| Store release | tag `v*` or a published GitHub Release | Upload the already-signed build | Play and App Store Connect credentials, with a protected environment so it cannot fire from a fork |

Use `pull_request`, not `pull_request_target`. The second form runs untrusted PR code with access to secrets.

Standard GitHub-hosted runners are free on a public repository, including macOS. That is the main reason this test repo can afford an iOS job. Pin the images (`ubuntu-24.04`, a specific `macos-15` or newer) and the Xcode version. Floating `macos-latest` changes Xcode underneath you and breaks the iOS job.

## Where the compile actually happens

| Approach | What GitHub Actions does | Fits this repo | Tradeoff |
| --- | --- | --- | --- |
| **Native workflows** | Ubuntu runs Gradle. macOS runs `pod install` and `xcodebuild`. | Best first choice. No new vendor, and the pipeline is the thing you are testing. | You own signing, caching, and Xcode pins. iOS jobs are slow (often 15–30 minutes). |
| **Fastlane on Actions** | Same runners, but lanes (`gym`, `gradle`, `match`, `pilot`, `supply`) wrap the commands. | Add this when you start shipping to TestFlight or Play. | Another Ruby layer on top of the CocoaPods Gemfile. Worth it once distribution exists, noisy before that. |
| **EAS Build** | Actions only runs `eas build`. Expo's cloud compiles and signs. | Works on a bare app after you add Expo config. | The build is not on GitHub Actions. Useful later for credentials, wrong tool if the goal is to learn Actions. |
| **Codemagic, Bitrise, Xcode Cloud** | GitHub stays the git host. Another CI compiles. | Skip for this repo. | You would be testing their pipeline, not Actions. |

Recommended path: native workflows now, Fastlane only when a lane is uploading to TestFlight or Play.

## Signing

**Android, two configs.** Debug CI can keep the debug keystore that React Native already commits. Release cannot. Right now `release` in `android/app/build.gradle` points at that debug keystore, so a "release" artifact from CI would not be a real release build. Generate an upload keystore, store it as a base64 GitHub secret plus the passwords, and let Play App Signing hold the real app key if you later use Play.

**iOS has three levels. Pick the level per event, not one scheme for everything.**

1. **Pull requests:** build for the simulator with code signing disabled. No Apple account, no certificate, no provisioning profile. This is the merge gate.
2. **Merge to `main`, still no Apple account:** archive with signing disabled and upload the `.xcarchive` as an artifact. It proves the release compile. It does not install on a phone.
3. **Installable IPA:** Apple Developer Program, a distribution certificate, and either an ad hoc profile (device UDIDs) or an App Store profile for TestFlight. Store the `.p12`, profile, and an App Store Connect API key (`.p8`) as secrets. A private Fastlane Match repo is the cleaner version of the same thing once more than one person signs builds. That Match repo stays private even though this app repo is public.

The iOS bundle id has to leave `org.reactjs.native.example.…` before any of level 3 works.

Nothing from signing belongs in the public repo: no `.jks`, `.p12`, `.mobileprovision`, or `.p8`.

## Where the binary goes

| Destination | When it makes sense | Accounts |
| --- | --- | --- |
| **Actions artifacts** | First version. Download the APK, AAB, or archive from the workflow run. Retention is configurable (default 90 days). | None |
| **Firebase App Distribution** | Testers install Android and iOS without store review. | Firebase project |
| **Play Internal + TestFlight** | The real mobile CD loop. | Google Play one-time fee, Apple Developer yearly fee |
| **Production tracks** | After the internal tracks are boring. Gate them with a GitHub Environment and a required reviewer. | Same accounts |

For a public test repo, artifacts on `main` are the right end state of v1. Store upload is a later workflow, not part of the PR job.

## Suggested build order

**Before any workflow file**

- `Gemfile.lock` and `Podfile.lock` are committed so CI installs the same pods every time.
- Both platforms use `com.deploymentapp`.
- Android release signing is separate from the debug keystore. Release stays unsigned until `ANDROID_UPLOAD_STORE_FILE` is set.
- Workflows cache npm, Gradle, and CocoaPods. Pull request runs cancel when a newer commit is pushed.

**v1 — PR and merge, no store accounts**

Workflows: `.github/workflows/pr.yml`, `.github/workflows/main.yml`, and the shared `.github/workflows/checks.yml`.

- On every PR to `main`: ESLint, `tsc`, Jest, `assembleDebug` on `ubuntu-24.04`, simulator build on `xcode-27` with signing off.
- On push to `main`: the same, plus `bundleRelease` and an unsigned iOS archive, uploaded as artifacts for 30 days.
- Manual run (`workflow_dispatch`) rebuilds Android, iOS, or both. CI builds `arm64-v8a` only, so the Android artifact is not a full Play bundle yet.

**v2 — installable builds**

- Android upload keystore secret, signed AAB on `main`.
- iOS signing secrets and an IPA.
- Optional Firebase App Distribution so a phone can install without Play or TestFlight.

**v3 — stores**

- Version name from `package.json`, Android `versionCode` and iOS build number from `github.run_number` so every `main` build is unique.
- Tag `v*` uploads to Play Internal and TestFlight through a protected environment.
- Production stays a manual approval.

## Choices that change the workflows

1. **Compile on Actions** (recommended) or hand the compile to EAS.
2. **v1 stops at artifacts**, or you already have Apple and Google accounts and want signed IPAs and AABs in the first workflows.
3. **iOS on every PR to `main`**, or iOS only after merge. Every PR is the better gate and the slower one. Android on every PR is cheap enough to always run.
4. **Distribution goal** after artifacts: Firebase, TestFlight plus Play Internal, or stop at downloadable artifacts.

Default if nothing else is chosen: native GitHub Actions. Checks plus Android debug on each PR to `main`, and an Android AAB plus an unsigned iOS archive as artifacts when that PR merges.

## Running the app locally

Node `>= 22.11.0`.

```sh
npm install
npm start
```

Android, in a second terminal:

```sh
npm run android
```

iOS, after CocoaPods is installed:

```sh
bundle install
bundle exec pod install
npm run ios
```
