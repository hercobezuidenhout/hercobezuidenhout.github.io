---
layout: post
title: "Building Doinfine: From Manual Uploads to a Release Pipeline"
date: 2026-12-31
categories: [doinfine]
tags: [github-actions, fastlane, release, ios]
excerpt: Uploading builds by hand gets old fast. Here is how Doinfine got one GitHub Actions workflow for tests, Google Play and TestFlight, including the Fastlane match problem that cost me an afternoon.
---

The first releases of Doinfine were manual. `flutter build appbundle`, open the Play Console, upload the `.aab`, write release notes, roll out to internal testing. On iOS, `flutter build ipa` on the Mac mini, drag the ipa into Transporter, wait for App Store Connect to process it, answer export compliance, add it to testers.

That is fine for release number one. By release number three it is tedious and easy to get wrong, like forgetting to bump the build number or uploading the wrong file.

On the 24th of December I replaced it with one workflow file, `.github/workflows/release.yml`, and two Fastlane setups. It was done in nine commits. Most of them were fixes.

## The shape of the workflow

The workflow is called "CI and release". It has four jobs: `test`, `android`, `ios` and `tag`.

Triggers:

- `pull_request`: runs tests only.
- `push` to `main`: runs tests only.
- `workflow_dispatch`: runs tests, then the release jobs you choose.

The `workflow_dispatch` trigger has two boolean inputs, `android` and `ios`, both default true. That was commit `0a1aeb3`. Before that, a manual run released both platforms, or you edited the workflow to skip one. Now you tick the boxes.

Permissions are `contents: read` at the top. The `tag` job asks for `contents: write` for itself.

## The test job

On `ubuntu-latest`:

```yaml
- uses: actions/checkout@v7
- uses: subosito/flutter-action@v2
  with:
    channel: stable
    flutter-version: ${{ vars.FLUTTER_VERSION }}
    cache: true
- run: flutter pub get
- run: flutter analyze
- run: flutter test
```

Flutter version comes from a repository variable, so bumping Flutter is a settings change, not a code change. Both release jobs have `needs: test`, so a red test stops the release.

## The Android job

Runs on `ubuntu-latest`, with a `concurrency` group called `android-release` so two runs do not upload at the same time.

The steps:

1. Checkout.
2. `actions/setup-java` with Temurin 17.
3. `subosito/flutter-action`.
4. `ruby/setup-ruby` with Ruby 3.4 and bundler cache, working directory `android`.
5. **Restore signing key.** The keystore is stored as a base64 secret (`ANDROID_KEYSTORE_BASE64`), along with `ANDROID_STORE_PASSWORD`, `ANDROID_KEY_PASSWORD` and `ANDROID_KEY_ALIAS`. The step decodes the keystore into `$RUNNER_TEMP/upload.jks` and writes `android/key.properties` pointing at it.
6. **Build.** `flutter build appbundle --release --build-number=$((GITHUB_RUN_NUMBER + 100))`.
7. **Upload to Play.** Runs `bundle exec fastlane internal` in `android/` with `APP_ID_ANDROID` and `PLAY_SERVICE_ACCOUNT_JSON`.

The Fastfile is 16 lines. One lane, `internal`:

```ruby
upload_to_play_store(
  package_name: ENV.fetch("APP_ID_ANDROID"),
  json_key_data: ENV.fetch("PLAY_SERVICE_ACCOUNT_JSON"),
  track: "internal",
  aab: "../build/app/outputs/bundle/release/app-release.aab",
  skip_upload_metadata: true,
  skip_upload_images: true,
  skip_upload_screenshots: true,
  skip_upload_changelogs: true
)
```

Play service account authentication is the standard way: a JSON key stored as a GitHub secret and passed to `upload_to_play_store` as `json_key_data`. The four `skip_upload_*` flags mean Fastlane only uploads the bundle and does not try to manage store listing metadata, images, screenshots or changelogs, which I still do by hand in the Play Console.

The build number trick (`GITHUB_RUN_NUMBER + 100`) gives every CI build a unique, increasing number tied to the run. The `+ 100` leaves room for local builds under 100 and keeps the shared Android/iOS counter in sync, since the iOS job uses the same formula.

## The iOS job

This is where things got interesting.

The iOS build has to happen on macOS with Xcode. My first version put it on `macos-26` (GitHub's hosted macOS runner). Commit `8df86e5` changed it to:

```yaml
runs-on: [self-hosted, macOS]
```

A self-hosted runner on my own Mac mini. The reasons: the signing certificates, the App Store Connect key and the Xcode setup already live on that machine, and it gives me control over the toolchain.

Steps:

1. Checkout.
2. `subosito/flutter-action` with the same version variable.
3. **Set up Ruby.** Instead of `ruby/setup-ruby`, the job uses the runner's own Ruby:
   ```yaml
   run: echo "$HOME/.rbenv/versions/3.4.10/bin" >> "$GITHUB_PATH"
   ```
   followed by `bundle install` in `ios/`. That was also part of commit `0a1aeb3`. On a self-hosted runner the Ruby is already installed with rbenv, and letting `ruby/setup-ruby` swap it out caused more trouble than it solved.
4. **Build config.** `flutter pub get` and `flutter build ios --config-only --no-codesign --build-number=$((GITHUB_RUN_NUMBER + 100))`. The `--config-only --no-codesign` step generates the Flutter config without building, and Fastlane's `build_app` does the actual archive and export with signing.
5. **Upload to TestFlight.** `bundle exec fastlane beta` in `ios/`.

Environment for that step: `APP_ID_IOS`, `APPLE_TEAM_ID` (repository variables), `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8_BASE64` (secrets), plus `MATCH_PASSWORD` and `MATCH_GIT_BASIC_AUTHORIZATION` (secrets).

## The Fastlane beta lane

The iOS Fastfile is more involved than Android's, because iOS code signing is involved.

```ruby
setup_ci

api_key = app_store_connect_api_key(
  key_id: ENV.fetch("ASC_KEY_ID"),
  issuer_id: ENV.fetch("ASC_ISSUER_ID"),
  key_content: ENV.fetch("ASC_KEY_P8_BASE64"),
  is_key_content_base64: true,
  in_house: false
)
```

The App Store Connect API key is stored as a base64 `.p8` file in a secret. `in_house: false` was a fix in commit `9325938`. If you do not set it, or set it wrong, the key can be treated as an enterprise (in-house) key, and the App Store Connect calls fail in confusing ways.

Then `match` brings down the signing certificate and provisioning profile:

```ruby
match(
  type: "appstore",
  readonly: true,
  app_identifier: app_identifier,
  team_id: team_id,
  api_key: api_key
)
```

`readonly: true` is deliberate. CI should never create or change certificates. It only reads what already exists. The Matchfile stores certificates in a private git repo with `storage_mode("git")` and `type("appstore")`, and gets the app identifier and team id from environment.

Then `update_code_signing_settings` points the Runner target's Release configuration at the `match AppStore <bundle id>` profile with manual signing and the Apple Distribution identity.

Then the build and upload:

```ruby
build_app(
  workspace: "Runner.xcworkspace",
  scheme: "Runner",
  export_method: "app-store",
  output_directory: "../build/ios",
  export_options: {
    provisioningProfiles: {
      app_identifier => profile_name
    }
  }
)

upload_to_testflight(
  api_key: api_key,
  skip_waiting_for_build_processing: true
)
```

`skip_waiting_for_build_processing: true` means the lane finishes once the upload is accepted. App Store Connect then processes the build in its own time.

## The match basic auth problem

Fastlane match needs to clone the certificates repo in CI. The repository is private, so CI needs credentials.

The secret is `MATCH_GIT_BASIC_AUTHORIZATION`. Fastlane expects its value to be the base64 encoding of `username:token`, where the token is a GitHub personal access token that can read the certificates repo. A few things that matter:

- Encode `username:token` as one string, no spaces around the colon.
- Strip the newline from the base64 output. `base64` wraps lines by default, and a trailing newline in the secret breaks the `Authorization: Basic ...` header.
- The token needs read access to the certificates repo. A classic or fine-grained token scoped to that repo works.
- Put the value in GitHub Actions secrets, not in a file in the repository.

Before wiring CI, I ran `fastlane match appstore` locally once to create the certificates and the provisioning profiles in the certificates repo. That local run needs the same three things: the App Store Connect API key, the match passphrase (`MATCH_PASSWORD`) and the repo credentials. Once the certificates exist, CI only reads them.

## The tag job

The last job creates a GitHub release when a release succeeds:

```yaml
tag:
  needs: [android, ios]
  if: always() && (needs.android.result == 'success' || needs.ios.result == 'success') && !contains(needs.*.result, 'failure') && !contains(needs.*.result, 'cancelled')
  runs-on: ubuntu-latest
  permissions:
    contents: write
```

It reads the version name from `pubspec.yaml` with `sed` and runs:

```sh
gh release create "v$VERSION-$((GITHUB_RUN_NUMBER + 100))" \
  --target "$GITHUB_SHA" --generate-notes
```

The `if` condition is specific because `needs` includes both platforms, and when you only release one, the other is skipped. The condition succeeds if at least one platform succeeded and neither failed or was cancelled. That fix also came in commit `0a1aeb3`.

## What I learned

**Start with the test job, then automate one platform at a time.** Android first (it is just a bundle and a JSON key), iOS second (signing is the hard part). Each platform got its own commits, and I could test the pipeline while the other side was still manual.

**Self-hosted runners need their own care.** The Ruby path was the first thing that broke. The runner's environment is not a clean GitHub-hosted image, so you tell it where the tools are instead of installing fresh ones.

**Keep secrets in GitHub secrets, and think about what CI does not need.** `readonly: true` on match means CI cannot damage the signing setup. The certs are created once, locally.

**Small flags matter.** `in_house: false`, `skip_waiting_for_build_processing: true`, `--no-codesign` with `--config-only`, the `+ 100` build number. Each one is a one-line fix that turns a confusing failure into a working release.

Now releasing Doinfine is: bump the version if needed, open Actions, run the workflow, tick the platform, and watch. Then check the build in Play Console or TestFlight. Much better than dragging files into Transporter.

Cheers!
