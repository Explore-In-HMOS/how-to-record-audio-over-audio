# How to record audio over audio

HarmonyOS smart watch codelab that records from the microphone with `AudioCapturer` into a raw PCM file and plays it back with `AudioRenderer`. The file is opened in append mode, so each new recording continues the previous one instead of replacing it. One page shows the recorder and player states with Record/Stop, Play/Pause and Release buttons. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS target 6.0.1(21), compatible 5.1.0(18) (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | Audio Kit (`audio.createAudioCapturer`, `audio.createAudioRenderer`), Core File Kit (`fileIo`), Ability Kit (`abilityAccessCtrl`) |
| Permissions | `ohos.permission.MICROPHONE` (`inuse`), requested at startup; if denied, the app asks again through settings and then closes itself |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | UI, file path `filesDir/record.pcm`, microphone permission flow |
| `entry/src/main/ets/service/Recorder.ets` | `@Observed` recorder: capturer from `SOURCE_TYPE_MIC`, `readData` writes to the file, interrupt handling, `stopAndSave` |
| `entry/src/main/ets/service/Player.ets` | `@Observed` player: renderer with `STREAM_USAGE_MUSIC`, `writeData` reads from the file, pauses on output device change and on forced interrupts, `stop` releases and closes the file |
| `entry/src/main/ets/service/Constants.ets` | Shared `streamInfo`: 48 kHz, stereo, S16LE, raw PCM |

## Audio notes

- Recorder and player must use the same `streamInfo`; the file has no header (raw PCM), so the format is only known from this constant.
- The capturer opens the file with `READ_WRITE | CREATE | APPEND`; this is what makes recordings stack. Drop `APPEND` (or delete the file) to start fresh.
- The player is created on the first Play and reused for later Play taps; Release (or the end of the file) stops, releases the renderer and closes the file descriptor.
- `state` strings mirror `audio.AudioState` names (`STATE_RUNNING` etc.); the UI compares against them.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch with a microphone and speaker. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep `requestPermissions` in `module.json5` in step with the permissions the code requests.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
