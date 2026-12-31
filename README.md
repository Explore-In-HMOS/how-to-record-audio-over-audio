> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/how-to-record-audio-over-audio/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# How to record audio over audio

This app shows how to record audio over audio.

# Preview

<div>
  <img src="screenshots/1.jpg" width="25%">
  <img src="screenshots/2.jpg" width="25%">
</div>

# Use Cases

- Record and play audio.
- Second record will continue the first one.

# Technology

## Stack

- **Languages**: ArkTS, ArkUI
- **Frameworks**: HarmonyOS SDK 5.1.0(18)
- **Tools**: DevEco Studio Version 6.0.1.251
- **Libraries**:
    - @kit.AbilityKit
    - @kit.AudioKit
    - @kit.CoreFileKit

## Required Permissions

- `ohos.permission.MICROPHONE`
  > To record audio

# Directory Structure

```
entry/src/main/ets/
├───entryability
│       EntryAbility.ets
├───entrybackupability
│       EntryBackupAbility.ets
├───pages
│       Index.ets
└───service
        Constants.ets
        Player.ets
        Recorder.ets
```

# Constraints and Restrictions

## Supported Device

* Huawei Watch 5

# License

**How to record audio over audio** is distributed under the terms of the MIT License
See the [LICENSE](./LICENSE) for more information.