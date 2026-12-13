<p align="center"><img src="logo.png" width="200" alt="SelfMax logo"></p>

# SelfMax

[![CI](https://img.shields.io/github/actions/workflow/status/n3vzery/SelfMax/build-apk.yml?style=flat&label=CI)](https://github.com/n3vzery/SelfMax/actions/workflows/build-apk.yml)
[![Release](https://img.shields.io/github/v/release/n3vzery/SelfMax?style=flat)](https://github.com/n3vzery/SelfMax/releases/latest)

SelfMax is an unofficial Android modification of the MAX messenger, built on WhiteMAX Mod. It cuts telemetry and background network activity from the original app and adds optional end-to-end encryption for individual chats.

No account bans for using WhiteMAX or similar mods had been reported as of July 2026. Installing a modification is still at your own risk.

## Download

Requires Android 8.0 or newer (minSdk 26).

1. Open the [latest release](https://github.com/n3vzery/SelfMax/releases/latest) and download the APK. The current version is 1.1.0, file `SelfMax-1.1.0.apk`.
2. Install the APK. Android will ask for permission to install apps from your browser or file manager; allow it for that one install.
3. Sign in with your MAX account as usual. The app is named SelfMax and carries its own icon.

SelfMax keeps the original package name, `ru.oneme.app`, but is signed with its own key, so it replaces MAX instead of sitting next to it. If Android refuses to install it over the official app, uninstall the official app first.

Updates after that come from inside the app: once per launch SelfMax checks the GitHub releases of this repository, and if a newer version exists it shows an update dialog. The APK then downloads through Android's DownloadManager, and tapping the finished download opens the system installer. Confirming the install stays with you, because Android does not allow silent installs for regular apps.

## What SelfMax changes

- Base: MAX 26.34.1 with WhiteMAX Mod 1.5.3, in the `26.34.1-1.5.3/` folder. Older bases stay in the repository but are not built.
- Telemetry: MyTracker, AppTracer crash reporting, RuStore metrics, the VK Push device id, advertising ids, and OneLog log uploads are disabled or cut, item by item below.
- Updater: the original MAX update mechanism, which took its version and APK address from MAX servers, is replaced by the GitHub release check described above.
- Chat encryption: per-chat end-to-end encryption switched on with a command typed in the chat, described below. It is off until both sides turn it on.

## Telemetry changes

An audit of WhiteMAX 1.5.3 found that its claimed MyTracker removal was not in the code: the init call was still there, gated only by a server flag. SelfMax works through those points one by one. Disabled here means the code path is bypassed or the component is switched off; the third-party SDK classes themselves mostly remain inside the APK, so this is not a claim that every tracker is deleted.

- MyTracker: initialization is bypassed in `smali/o6.smali` with an unconditional jump over the whole block, so `initTracker`, `setCustomUserId` with the account id, and `getInstanceId` are unreachable whatever the server flag `mytracker-enabled` says.
- AppTracer: `TracerCrashReportLite.reportException`, the single point that sent non-fatal crash and performance reports to sdk-api.apptracer.ru, returns immediately. Object construction and callers are untouched.
- RuStore: the `SendMetricsEventJobService` component that sent metrics to stats-dg.rustore.ru is removed from the manifest. The RuStore push service stays.
- VK Push: `VkpnsDeviceIdContentProvider` is set to `enabled=false, exported=false` and the `com.vk.push.GET_DEVICE_ID` intent is removed from `<queries>`, so other VK apps cannot read this device id and SelfMax does not read theirs. Push services stay.
- Advertising ids: the Google Advertising ID and Huawei OAID read points are neutralized through the original app's own "identifier unavailable" paths, so callers get null, the same as when reading the id fails.
- OneLog: both upload services (`ru.ok.android.onelog.UploadService` and `ru.ok.android.externcalls.analytics.internal.upload.UploadService`) are `enabled=false` in the manifest. Logs are still collected locally; the upload jobs never run.

## Chat encryption

Encryption is per chat and local: messages are encrypted on the device, the MAX server only sees ciphertext, and only clients that entered the same phrase in that chat can read them. There is no settings screen yet. You turn it on with a command typed as a message in the chat itself; the app intercepts the command locally, so it is never sent to the other side or the server.

To turn it on together:

1. Both people install SelfMax and open the chat.
2. Each of them sends `/smx <shared phrase>` in that chat, for example `/smx blue bird 42`. The phrase must match exactly, character for character.
3. The app shows a toast: "SelfMax: encryption ON for this chat". The command itself does not reach the other side.
4. From then on, new messages in that chat leave encrypted and decrypt only on devices holding the same phrase.

The other commands, also sent as a plain message in the chat:

- `/smx SMX1.<...>` turns encryption on from a pairing string instead of a phrase. The string is `SMX1.` plus the phrase in base64url, so it can travel over any channel.
- `/smx status` shows a toast with the encryption state of this chat.
- `/smx off` turns encryption off in this chat and deletes the stored key.

A message counts as a command only when the whole message is the command: "send me /smx off" is an ordinary message. The words `off` and `status` are reserved and cannot be a one-word phrase.

Under the hood, in `selfmax-crypto/`: the key comes from PBKDF2-HMAC-SHA256 with 210,000 iterations and a salt bound to the chat id, so one phrase gives a different key in every chat. Messages use AES-256-GCM with a random 12-byte nonce, and the ciphertext is encoded as text so it travels as an ordinary message. Sending fails closed: if encryption fails or the encoded text would exceed 2,000 characters, nothing is sent instead of falling back to plaintext.

Limits worth knowing: editing an already sent message is not covered by encryption, and the chat list preview and push notifications show ciphertext, because decryption happens on the device after the message loads.

## What still leaves the device

- Part of the one.me / OneLog statistics travels over the main MAX protocol to MAX servers (max.ru, api2.ok.ru, and others). It is not a separate SDK and cannot be cut with smali edits without breaking the protocol itself. Only the separate OneLog upload services are off.
- Firebase Installations stays on purpose: FCM push needs the Firebase Installation ID when registering the push token. Firebase Analytics, Crashlytics, and RemoteConfig are not in the build.
- AppTracer's local collectors (minidump, disk and heap workers) still run locally. Only the report upload is cut.
- App permissions are not trimmed. Contacts, location, and the rest stay, because messenger and call features use them.
- The user agreement link inside the app still points to whitemaxmod.com, inherited from WhiteMAX.

## Building from source

The repository holds the decompiled app, not MAX source code, which is not public. The layout:

- `26.34.1-1.5.3/` is the current base: manifest, resources, and the smali trees that get packed into the APK.
- `selfmax-crypto/` is the Java source of the chat encryption, with JVM tests. CI compiles it and converts it to a fourth smali tree before packing.
- `selfmax-core/` is the Rust core described below.
- `.github/workflows/build-apk.yml` is the full build recipe and the source of truth for it.

CI builds the APK on every push to `main` and publishes a release on version tags. To build locally, follow that workflow: it sets up Java 17 and apktool 2.10.0, compiles `selfmax-crypto/`, then packs with `apktool b 26.34.1-1.5.3`, zipaligns, and signs with apksigner. A locally signed build will not install over the release build unless it carries the same signature.

## Rust core

`selfmax-core/` holds the same chat encryption protocol in Rust (PBKDF2, AES-256-GCM, wire encoding, `SMX1.` pairing), with a JNI bridge and a Java wrapper, `one.me.selfmax.Core`. The Build Core workflow compiles it to `libselfmax_core.so` for arm64-v8a and runs its tests. The library is not inside the APK yet; the app still uses the Java implementation from `selfmax-crypto/`. Details are in [selfmax-core/README.md](selfmax-core/README.md).

## Versioning and releases

SelfMax has one version everywhere, semver `MAJOR.MINOR.PATCH`, currently 1.1.0. MAJOR grows on a new MAX base or a breaking change, MINOR on a batch of features, PATCH on every release. The version lives in four places that must agree, and CI fails a tag build when they do not:

- `VERSION` in the repository root: `1.1.0`
- `versionName` in `26.34.1-1.5.3/apktool.yml`: `1.1.0`, with `versionCode` `2001000`, which is `1000000 + MAJOR * 1000000 + MINOR * 1000 + PATCH`
- `CURRENT_BUILD` in `26.34.1-1.5.3/smali/selfmax/Updater.smali`: `1001000`, the same number without the leading million
- the GitHub release tag `v1.1.0` and the file `SelfMax-1.1.0.apk`, whose name CI takes from the tag

To ship an update: bump the version in all four places, commit, and push a `v<version>` tag. CI builds the APK and publishes the release, and the in-app updater picks it up from there. Builds up to 1.0.5 used `selfmax-<number>` tags; anyone still on build 4 or older needs one manual APK install from a release, after which the updater works again.

## Contributing

Issues and pull requests are welcome. For a bug report, name the SelfMax version from the app and the MAX base it sits on; for encryption problems, say whether `/smx status` shows the chat as encrypted on both devices, and never paste your phrase or a pairing string into an issue.

## Donations

If you find this project useful, you can support its development:

- Solana: `CyAcEFouumgnAqm4Z24frQVgwuRDapLK3FnMtVPRLYKN`
- Ethereum: `0x064532f115223298bd34551cea3b5563c101a115`
- Bitcoin (SegWit): `bc1ql8k70eavvyllcxafxq6jvsgf47zepzl7d3qegu`
- Bitcoin (Taproot): `bc1pdqzfvxfwwrsn63c96dqzcxsekmufe52hrwgskwxmm64uep7mphuqmafdel`

## Disclaimer and license

SelfMax is an unofficial, non-commercial modification. It claims no rights to the MAX messenger, and ООО "Коммуникационная Платформа" has no connection to this project. The license terms that ship with the repository are in [LICENSE.md](LICENSE.md).
