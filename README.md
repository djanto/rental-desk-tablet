# Car rental handover (Android, Kotlin)

![arm64](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey) ![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![MIT](https://img.shields.io/badge/license-MIT-green)

## What's new

**0.1.0** — first cut

- Full-screen, keeps the screen on
- Timer-driven reset between people
- Operator PIN fallback
- Counts failures and hands over to a person

**Unreleased** — planned

- Device-owner lock task mode
- Attract screen with rotating instructions
- Remote reset over MQTT
- Accessibility pass (large text, voice prompts)

## About

A full-screen kiosk for the handover desk that resets itself after every driver and has an operator fallback. At handover the desk compares the person collecting the car with the booking photo.

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

## Getting started

- [ ] The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- [ ] Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
- [ ] Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
- [ ] Deploy to a phone, not an emulator.
- [ ] Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## Links

If a face check is only one step in your onboarding (ID scan, liveness, then match), the [idv-agent](https://github.com/faceonlive/idv-agent) repo chains those together on the server side.
