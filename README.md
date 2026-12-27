# System.Run — XcodeGen + Codemagic project

This is a source project package. It is **not an IPA** and has not been built or signed yet.

## What's included

- SwiftUI app for saving/editing notes.
- Custom keyboard extension target.
- Shared App Group entitlements for the app and keyboard.
- `project.yml` for generating `SystemRun.xcodeproj` with XcodeGen.
- `codemagic.yaml` with:
  - `ios-unsigned-check`: compiles the app and keyboard without signing.
  - `ios-signed-ipa`: creates a signed development IPA after signing assets are configured in Codemagic.

The keyboard types only into the currently focused text field. Its repeat function does not press Return or send messages. The trigger substitutions work only when typing through this keyboard.

## Before building: set your own identifiers

The values below are placeholders. Replace them with identifiers registered for your Apple Developer team:

- App bundle ID: `com.example.SystemRun`
- Keyboard extension bundle ID: `com.example.SystemRun.Keyboard`
- App Group: `group.com.example.SystemRun`

Update these locations consistently:
1. `project.yml` — both `PRODUCT_BUNDLE_IDENTIFIER` values.
2. `App.entitlements` and `Keyboard.entitlements` — the App Group string.
3. `SharedStore.swift` — `appGroup`.

The app and keyboard must use the same App Group. The App Group must be enabled for both identifiers in the Apple Developer account used for signing.

## Upload to GitHub

1. Open your `AUTOTyping` GitHub repository.
2. Choose **Add file → Upload files**.
3. Upload the contents of this folder (the files themselves, not the containing folder or ZIP).
4. Make sure `codemagic.yaml` and `project.yml` are in the repository's top/root level, beside the Swift files.
5. Commit the changes.

## Codemagic: first verify the source compiles

1. Open your Codemagic app for this repository.
2. Refresh/check for configuration files.
3. Choose workflow `ios-unsigned-check`.
4. Start the build.
5. This workflow checks that Xcode can compile both targets. It does **not** create an installable IPA.

## Codemagic: create a signed IPA

The `ios-signed-ipa` workflow requires valid Apple signing assets in Codemagic:
- an Apple Development certificate/private key,
- a matching provisioning profile for the app,
- a matching provisioning profile for the keyboard extension,
- App Group capability enabled for both bundle IDs.

Upload/manage signing assets in Codemagic's Code signing identities settings. The bundle IDs and App Group in the Apple Developer portal must match this project exactly. A signed IPA is only produced if signing succeeds.

Do not share Apple passwords, certificate private keys, or provisioning-profile secrets in chat. If you're under 18, ask a parent/guardian to help with Apple Developer account and signing setup.

## Notes

- XcodeGen is installed by the Codemagic workflow and generates `SystemRun.xcodeproj` from `project.yml`.
- A custom keyboard is a separate iOS app-extension target embedded inside the containing app.
- iOS may limit third-party keyboard use in secure text fields and some system contexts.
- Enabling open access allows the keyboard to access the shared App Group container. Only enable a keyboard you trust.
