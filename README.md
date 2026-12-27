# Number Run

▶️ **[Play the WebGL demo](https://ahsan-rana007.github.io/Number-Run/)**

A hyper-casual runner built in Unity where you control a running number. Drag to steer through gates that add or subtract from your number, grow it as large as you can, and reach the end of each level.

## Gameplay / Features

- Drag-to-steer runner controls with a following camera
- Number gates that change your running total as you pass through them
- The number is built from individual digit models that line up as it grows
- 10 handcrafted levels with a level loader scene
- Particle effects, sounds and a hyper-casual mobile UI kit
- AdMob integration for banner/interstitial/rewarded ads

## Tech Stack

- Unity 2021.3.12f1
- C#
- TextMesh Pro, Unity UI (uGUI), FBX format package
- Google Mobile Ads (AdMob) SDK

## Project Structure

- `Assets/Scripts/` — runner controller, gates, number building, camera, UI and ads
- `Assets/Scenes/` — LevelLoader plus Level 1 to Level 10
- `Assets/numbers/`, `Assets/Prefabs/`, `Assets/Materials/`, `Assets/Sounds/` — digit models and content
- `Assets/GoogleMobileAds/` — AdMob SDK
- `Packages/` and `ProjectSettings/` — Unity package and project configuration

## Getting Started

1. Open the project in Unity 2021.3.12f1 (or a compatible 2021.3 LTS version).
2. Open `Assets/Scenes/LevelLoader.unity`, the first scene in the build settings.
3. Press Play and drag to steer, or build for Android/iOS from Build Settings.

## Notes

- AdMob IDs in this repository are placeholders — replace them with your own app and ad-unit IDs before publishing.
