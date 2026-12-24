# Little Love Studio — Interactive Text Portrait

A small, static HTML/CSS/JavaScript project. The uploaded sample photo is in `assets/default-photo.webp`.

## Run locally

Open `index.html` in a modern browser. For the most reliable local preview, run a tiny local server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html`, `README.md`, and the `assets` folder (keep the folder structure).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish. Your shareable site URL will appear in the Pages section.

## Use

- Choose a photo to replace the sample image.
- Move the mouse over the portrait; on touch screens, drag a finger.
- Change the words and cursor reveal radius.
- Use **Save image** to export the current artwork.

No build tools or external libraries are required.
