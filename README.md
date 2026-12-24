# I Love You — Full-screen Photo Reveal + TV Effect

A single-file romantic animation for GitHub Pages.

## Reveal sequence
- The opening screen and existing romantic text/particle animation stay intact.
- After pressing **Next**, the original portrait first appears cleanly, full-screen, with the full image visible (no crop).
- After a short pause, only the final portrait receives a subtle old-TV treatment: scanlines, flicker, and a slightly monochrome/sepia look.
- The TV effect is not applied to the opening screen, text, or background.

## Publish on GitHub Pages
1. Replace the repository's `index.html` with this updated `index.html`.
2. Commit the change.
3. Open **Settings → Pages**.
4. Set **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your existing Pages URL stays the same.

## Photo quality
The embedded original image data is preserved. The image is shown with `object-fit: contain` so the full portrait is visible without cropping. The TV treatment is a visual overlay/filter and does not replace or compress the embedded photo.
