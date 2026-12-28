# CodeQuest Academy 2.0 — Creator Studio

A mobile-first JavaScript, JSON, and Minecraft Bedrock add-on learning studio packaged for Android with Capacitor.

## What's new in 2.0

- A 12-stage, step-by-step Bedrock add-on tutorial: pack structure, manifests, BP entities, AI components, client entities, geometry, textures, render controllers, animations, particles, Script API, testing, and debugging.
- A live 3D block-character entity behavior simulator powered by Three.js. It reads selected values from Minecraft-style entity JSON (health, movement, gravity, scale, jump power, random-stroll/follow-owner presence) and animates a preview.
- A JavaScript playground that runs in a Web Worker, supports async/await, and can be stopped after a selectable 5/15/30-second limit. This prevents a normal infinite loop from freezing the app UI.
- Vite bundles Three.js into the app so the preview does not depend on a runtime CDN.
- Capacitor Android build workflow and custom app icon assets retained.

## Important simulator limitations

The Entity Lab is an educational approximation, **not the Minecraft Bedrock engine**. It does not implement Minecraft's full component schema, pathfinding, Molang, geometry/texture import, animation controllers, or the Script API. The preview uses a simple block character and maps a small set of known component values to visual behaviour. JSON syntax validation is not Minecraft schema validation. Always test the actual pack in Minecraft and check the content log.

The JavaScript playground runs ordinary browser JavaScript in a Web Worker. It cannot import `@minecraft/server`, access the Minecraft world, or execute Bedrock Script API code. Script API samples must be tested in a real Bedrock world with a compatible manifest dependency.

## Run locally

Requires Node.js 22 or a recent supported Node version.

```bash
npm install
npm run dev
```

Open the local Vite URL. To create a production web bundle:

```bash
npm run build
```

## Build Android APK with GitHub Actions

1. Upload the entire project folder to a GitHub repository (including `.github/workflows/android-apk.yml`, `assets/`, and `public/`).
2. Commit to `main` or run **Actions → Build CodeQuest Academy 2.0 APK → Run workflow**.
3. Download the `codequest-academy-2-debug-apk` artifact.
4. Extract and install `app-debug.apk` on your Android device.

The workflow creates a debug APK for personal testing. It uses Node 22, Java 21, Vite, Three.js, and Capacitor 7. It does not create a Play Store-signed release.

## Notes

- Learning progress and tutorial checklist are stored locally in the app's WebView storage.
- Export your learning progress from the Profile page before clearing app data.
- The worker runner has a maximum 30-second execution window and a 100 KB code input limit. Long-running server programs and persistent processes are outside its scope.
- For Minecraft-specific APIs and schema changes, use the official [Minecraft Creator documentation](https://learn.microsoft.com/minecraft/creator/) and [Script API reference](https://learn.microsoft.com/minecraft/creator/scriptapi/).
