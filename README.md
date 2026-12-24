# I Love You — Cinematic Photo Reveal

A single-file romantic animation for GitHub Pages.

## Features
- Opening screen with animated floating romantic words and an "I LOVE YOU" title.
- Press **Next** for a cinematic, letterbox-style photo reveal.
- The original supplied photo is embedded directly in `index.html` at its full available source resolution.
- Smooth mouse and touch movement on the revealed portrait.
- No separate image upload or assets folder is required.

## Publish on GitHub Pages
1. Upload `index.html` to the root of your repository (replace the old one).
2. Commit the change.
3. Open **Settings → Pages**.
4. Set **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your existing Pages URL stays the same.

## Photo quality note
The embedded photo is the original uploaded image (591 × 960 pixels). The code does not downscale it before embedding. It cannot restore detail that is not present in the original file.
