# Going Down

A roughly 30-minute VR horror experience by v01D Games, for Quest 3 and Pico 4. It also runs on a phone or desktop browser. No dying, no guns, no fail state.

> **Warning: extremely intense.** Flashing and strobing lights, sudden loud jump scares, gore, and long falling sequences that can cause motion sickness in VR. Not for children. Do not play if you have photosensitive epilepsy.

## Put it online

1. Create a public GitHub repository.
2. Upload `index.html` to it.
3. Open Settings > Pages, choose "Deploy from a branch", then `main` and `/ (root)`.
4. Open the address it gives you in the headset's browser and choose Enter VR.

VR only starts on an https address. Opening the file directly will play it on the flat screen only.

## Build from source

    npm install
    npm run build

The result is `dist/index.html`. The studio name is in `src/page.html` and `src/main.js`. The floors are in `src/story.js` and `src/story2.js`.

The Python scripts in `tools/` generated the models, textures, sounds and voices. They use fixed paths from the original workspace, so edit those before running them again. You do not need them to build.

## Credits

- three.js, MIT License
- Human base mesh, rig and shape targets from MakeHuman, CC0: https://github.com/makehumancommunity/makehuman
- Voices synthesized with Piper using the test voice from https://github.com/rhasspy/piper, then processed
- Everything else (levels, creatures, textures, sound effects, music) was made for this project
