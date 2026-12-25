---
layout: post
title: "Building Doinfine: GitHub Actions Workflow and Fastlane for Releases"
date: 2026-12-31
categories: [doinfine]
tags: [github-actions, fastlane, release, ios]
excerpt: The release.yml jobs, the Android and iOS Fastfiles, the Matchfile, the secrets they read and the build number formula.
---

{% raw %}
On 24 December I replaced the manual uploads with `.github/workflows/release.yml` and two Fastlane setups in `android/fastlane` and `ios/fastlane`. The commits, oldest first:

```
39e09a7 feat: update build for CI/CD
2318147 feat: Add fastlane for android
00e7df7 fix: Flutter analyze and test
916483e feat: Update version number back to 1.0.0
99a2020 feat: add fastlane match and TestFlight beta lane for iOS
2f3ef86 feat: add iOS TestFlight release job to workflow
9325938 fix: set in_house false for App Store Connect API key in beta lane
8df86e5 chore: run iOS release job on self-hosted macOS runner
0a1aeb3 ci: add platform inputs and use runner Ruby for self-hosted iOS job
```

## Triggers and jobs

The workflow is named "CI and release". It runs on `pull_request`, on `push` to `main`, and on `workflow_dispatch` with two boolean inputs:

```yaml
on:
  workflow_dispatch:
    inputs:
      android:
        description: 'Release Android to Google Play'
        type: boolean
        default: true
      ios:
        description: 'Release iOS to TestFlight'
        type: boolean
        default: true
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
```

There are four jobs: `test`, `android`, `ios` and `tag`. The release jobs have `needs: test` and only run on `workflow_dispatch` on `refs/heads/main` when their input is true.

## test job

```yaml
test:
  runs-on: ubuntu-latest
  steps:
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

`FLUTTER_VERSION` is a repository variable. `APP_ID_ANDROID`, `APP_ID_IOS` and `APPLE_TEAM_ID` are also repository variables.

## android job

Runs on `ubuntu-latest` with `concurrency: group: android-release`. It sets up Java 17 (Temurin), Flutter, and Ruby 3.4 with bundler cache in `android`. Then it restores the keystore from secrets:

```yaml
- name: Restore signing key
  env:
    KEYSTORE: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
    STORE_PASSWORD: ${{ secrets.ANDROID_STORE_PASSWORD }}
    KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
    KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
  run: |
    echo "$KEYSTORE" | base64 --decode > "$RUNNER_TEMP/upload.jks"
    printf 'storeFile=%s\nstorePassword=%s\nkeyPassword=%s\nkeyAlias=%s\n' \
      "$RUNNER_TEMP/upload.jks" "$STORE_PASSWORD" "$KEY_PASSWORD" "$KEY_ALIAS" \
      > android/key.properties
```

Then the build and upload:

```yaml
- name: Build
  run: |
    flutter pub get
    flutter build appbundle --release \
      --build-number=$((GITHUB_RUN_NUMBER + 100))
- name: Upload to Play
  working-directory: android
  run: bundle exec fastlane internal
  env:
    APP_ID_ANDROID: ${{ vars.APP_ID_ANDROID }}
    PLAY_SERVICE_ACCOUNT_JSON: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
```

`android/Gemfile` contains `gem "fastlane"`. `android/fastlane/Fastfile`:

```ruby
default_platform(:android)

platform :android do
  lane :internal do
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
  end
end
```

The `skip_upload_*` flags leave listing metadata, images, screenshots and changelogs alone; only the `.aab` is uploaded.

## ios job

The iOS job runs on a self-hosted macOS runner:

```yaml
runs-on: [self-hosted, macOS]
```

Commit `8df86e5` changed the runner from `macos-26` to this. The steps:

1. Checkout and `subosito/flutter-action`.
2. Add the runner's Ruby to `GITHUB_PATH`, then install gems in `ios`:

   ```yaml
   - name: Set up Ruby
     run: echo "$HOME/.rbenv/versions/3.4.10/bin" >> "$GITHUB_PATH"
   - name: Install gems
     working-directory: ios
     run: bundle install
   ```

3. Generate the Flutter build config without codesigning:

   ```yaml
   - name: Build config
     run: |
       flutter pub get
       flutter build ios --config-only --no-codesign \
         --build-number=$((GITHUB_RUN_NUMBER + 100))
   ```

4. Run the beta lane:

   ```yaml
   - name: Upload to TestFlight
     working-directory: ios
     run: bundle exec fastlane beta
     env:
       APP_ID_IOS: ${{ vars.APP_ID_IOS }}
       APPLE_TEAM_ID: ${{ vars.APPLE_TEAM_ID }}
       ASC_KEY_ID: ${{ secrets.ASC_KEY_ID }}
       ASC_ISSUER_ID: ${{ secrets.ASC_ISSUER_ID }}
       ASC_KEY_P8_BASE64: ${{ secrets.ASC_KEY_P8_BASE64 }}
       MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
       MATCH_GIT_BASIC_AUTHORIZATION: ${{ secrets.MATCH_GIT_BASIC_AUTHORIZATION }}
   ```

`ios/Gemfile` contains `gem "fastlane"`. `ios/fastlane/Matchfile`:

```ruby
storage_mode("git")
type("appstore")
git_url("https://github.com/hercobezuidenhout/doinfine-certificates.git")
app_identifier(ENV.fetch("APP_ID_IOS"))
team_id(ENV.fetch("APPLE_TEAM_ID"))
```

`ios/fastlane/Fastfile`:

```ruby
default_platform(:ios)

platform :ios do
  lane :beta do
    app_identifier = ENV.fetch("APP_ID_IOS")
    team_id = ENV.fetch("APPLE_TEAM_ID")
    profile_name = "match AppStore #{app_identifier}"

    setup_ci

    api_key = app_store_connect_api_key(
      key_id: ENV.fetch("ASC_KEY_ID"),
      issuer_id: ENV.fetch("ASC_ISSUER_ID"),
      key_content: ENV.fetch("ASC_KEY_P8_BASE64"),
      is_key_content_base64: true,
      in_house: false
    )

    match(
      type: "appstore",
      readonly: true,
      app_identifier: app_identifier,
      team_id: team_id,
      api_key: api_key
    )

    update_code_signing_settings(
      use_automatic_signing: false,
      path: "Runner.xcodeproj",
      targets: ["Runner"],
      build_configurations: "Release",
      sdk: "iphoneos*",
      team_id: team_id,
      code_sign_identity: "Apple Distribution",
      profile_name: profile_name
    )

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
  end
end
```

`in_house: false` came from commit `9325938`. `readonly: true` on `match` means CI reads the existing certificates and profiles and does not create new ones. `skip_waiting_for_build_processing: true` lets the lane finish after the upload is accepted.

## match credentials

`match` clones the certificates repo over HTTPS. `MATCH_GIT_BASIC_AUTHORIZATION` is base64 of `username:token`, where the token can read that repo. Strip any newline from the base64 output so the basic auth header is valid. Run `fastlane match appstore` once locally to create the certificates and profiles before CI reads them.

There is no `Appfile` in either Fastlane folder; the app identifiers and team id come from the environment variables listed above.

## tag job

```yaml
tag:
  needs: [android, ios]
  if: always() && (needs.android.result == 'success' || needs.ios.result == 'success') && !contains(needs.*.result, 'failure') && !contains(needs.*.result, 'cancelled')
  runs-on: ubuntu-latest
  permissions:
    contents: write
  steps:
    - uses: actions/checkout@v7
    - env:
        GH_TOKEN: ${{ github.token }}
      run: |
        VERSION=$(sed -n 's/^version: *\([^+ ]*\).*/\1/p' pubspec.yaml)
        gh release create "v$VERSION-$((GITHUB_RUN_NUMBER + 100))" \
          --target "$GITHUB_SHA" --generate-notes
```

The `if` condition allows one platform to be skipped and still creates the release when the other succeeded. Commit `0a1aeb3` added the platform inputs and this tag condition.

## Conclusion

The workflow tests on every push and pull request, and releases Android to Play internal testing and iOS to TestFlight on a manual run with platform checkboxes. The build number is `GITHUB_RUN_NUMBER + 100` on both platforms, and the tag job creates a GitHub release named `v<version>-<build number>`.

Cheers!
{% endraw %}
