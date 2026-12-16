# AI Girls 3D Avatar Studio

A free, local-first 3D avatar customization & dress-up studio running in the browser at 60 FPS — no account, no software install, zero external network requests.

## Live Demo

- Play in browser: https://fanhhh1103.github.io/ai-girls-3d-avatar-studio/

## Features

- **5 Rigged 3D Presets**: Dafeiyu, Hakimi, Xiaoke, Bailong, and Grok.
- **Full Look Customization**: Head/body proportions, hair & outfit tint, 4 UV-painted facial expressions, and 10 mix-and-match accessories.
- **Audio Lip-Sync Test**: Drop any local WAV/MP3 clip to preview real-time lip-sync movement.
- **One-Click `.glb` Export**: Export your customized 3D character directly as a standard `.glb` file ready for Three.js, Blender, or web games.

## Local Run

Serve this folder with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Credits & License

- Inspiration: [@azakhary](https://x.com/azakhary/status/2132220626429424111)
- License: MIT (see `LICENSE` and `THREE-LICENSE.txt`).
