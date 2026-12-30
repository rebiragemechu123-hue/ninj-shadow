# NINJA SHADOW — Godot 4 starter

A beginner-friendly 3D-style ninja obstacle-course game for PC and Android.
The starter focuses on movement, jumping, avoiding training barriers, and collecting energy orbs.

## Requirements
- Godot 4.3 or newer
- Windows 10/11 for PC development
- For Android export: Android SDK + OpenJDK 17 configured in Godot Editor Settings

## Run on PC
1. Install Godot 4.3 or newer from https://godotengine.org/download
2. Extract this ZIP.
3. Open Godot and choose **Import**.
4. Select the `project.godot` file inside this folder.
5. Press **F6** or **F5** to run.

## Controls
- W / Up Arrow: move forward
- S / Down Arrow: move backward
- A / Left Arrow: move left
- D / Right Arrow: move right
- Space: jump
- On-screen arrows and JUMP button: touch controls for Android

## Export to Android
1. Install OpenJDK 17 and Android Studio / Android SDK.
2. In Godot, open **Editor > Editor Settings > Export > Android**.
3. Set the Java SDK and Android SDK paths.
4. Install export templates from **Editor > Manage Export Templates**.
5. Open **Project > Export**, add an **Android** preset, then export an APK.
6. Test the APK on your own Android device.

Android export setup can vary by Godot version and SDK. Follow the official guide:
https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html

## Publish the source on GitHub
1. Sign in at https://github.com
2. Click **New repository** and name it `ninja-shadow`.
3. Choose **Public** (or Private if you prefer) and create it.
4. In the repository, choose **Add file > Upload files**.
5. Upload the contents of this extracted project folder (including `project.godot`, `scenes`, and `scripts`).
6. Click **Commit changes**.

GitHub stores and shares your Godot source project. GitHub Pages is for static websites; it does not directly run a Godot desktop/Android game. You can attach exported builds to a GitHub Release when ready.

## Project structure
- `project.godot` — Godot project settings
- `scenes/main.tscn` — main scene
- `scripts/main.gd` — builds the course, camera, collectibles, and touch UI
- `scripts/player.gd` — player movement and jumping

## Notes
This is a playable starter prototype, not a finished commercial game. It uses simple built-in 3D shapes so no external art assets are needed.
# 🥷 NINJA SHADOW

A 3D-style ninja adventure game for PC and Android, built with Godot 4.

## Features
- 3D ninja character
- Third-person camera
- Movement and jumping
- Training obstacles
- Energy orb collection
- Touchscreen controls

## Platforms
- Windows PC
- Android

## Engine
Godot 4

## Developer
NINJA SHADOW Team
