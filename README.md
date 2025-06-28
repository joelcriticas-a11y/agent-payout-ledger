# Audit trail for the agent counter

Logs every decision for the customers to an append-only file, with no images, and can purge by age.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

- [ ] The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- [ ] Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
- [ ] Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- [ ] Use a physical device; liveness needs a real camera.
- [ ] Identify a few photos, then watch the history fill. *Purge* removes old entries.

## Questions

### How are failures handled?

Three failures lock the attempt and point the agent at the manual procedure.

### Why no images in the log?

You rarely need them to answer what happened, and you really do not want to store them if you can avoid it.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Early and small. The flow works end to end in the sample, but expect rough edges.

## Files

- `App.kt`
- `AuditLog.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

Part of a bigger onboarding flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).
