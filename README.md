# exchange-offline-queue

Works with no signal at the withdrawal screen and syncs decision results to your server whenever a connection appears.

## Decisions

**Everything runs on the device.** Adds a liveness-gated selfie to withdrawals above a limit. A phone at the withdrawal screen should keep working when the network does not, and biometric images should not travel for a simple check.

**Liveness before the match.** A spoof should never get a similarity score to argue about.

**One thing per project.** Each decision goes into a small SQLite outbox. A WorkManager `CoroutineWorker` posts pending rows to your endpoint when the network is available, backs off on failure, and deletes rows only after a 2xx. Only the result and ids are sent, never an image.

**Thresholds live in one file.** `Policy.kt`, because the right numbers depend on your cameras: 0.85 for matching and 0.70 for liveness are where I started.

**Screen replays are the attack that matters here, so the liveness threshold is higher than the match one.**

## Setup

- [ ] `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- [ ] Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- [ ] Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- [ ] Use a physical device; liveness needs a real camera.
- [ ] Identify a photo with airplane mode on, then turn it off and watch the queue drain.

## Credit and related

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

When you outgrow a single on-device check, [idv-agent](https://github.com/faceonlive/idv-agent) is the FaceOnLive reference for the complete identity-verification flow.
