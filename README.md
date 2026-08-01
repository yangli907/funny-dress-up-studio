# Funny Dress-Up Studio

A bright, private, kid-friendly digital paper-doll game. Upload a photo, line up the face, choose a funny hairstyle and outfit, then save a PNG. Everything runs in the browser; there is no account, advertising, analytics, server, cookie-based tracking, or photo upload. The chosen photo exists only in the current page session.

## Features

- Canvas-based 800 × 1200 character export
- Simple photo repositioning and zooming cropper
- Nine hairstyles and ten choices each for tops, bottoms, and shoes
- Random outfit, reset, gentle sound toggle, keyboard buttons, touch swiping, responsive layout, and reduced-motion support
- Original placeholder SVG asset set and editable wardrobe data
- Original AI-generated photorealistic studio backdrop with fabric-style shading

## Test locally

Open `index.html` directly where your browser permits it. A local static server is preferred:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a new GitHub repository.
2. Upload or push all project files to the `main` branch.
3. Open the repository **Settings**.
4. Open **Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select the `main` branch and the `/ (root)` folder.
7. Save the configuration.
8. Open the generated GitHub Pages URL after deployment completes.

All paths are relative, so this works at `https://username.github.io/funny-dress-up-studio/`. It is a single static page, so refreshing never depends on routing or a backend.

## Structure

`index.html` is the page, `styles.css` is the responsive design, and `script.js` contains the canvas drawing, wardrobe data, cropper, audio, and export. `assets/` holds starter artwork and `docs/asset-guide.md` explains the common canvas alignment.

## Adding clothes

See [the asset guide](./docs/asset-guide.md). Keep artwork transparent, original, and aligned to the shared 800 × 1200 canvas. Add its friendly display name in `script.js`.

## Browser notes and troubleshooting

Current Chrome, Edge, Firefox, Safari, Mobile Safari, and Chrome for Android are supported. If upload does not open, use a current browser and confirm it allows file selection. If saving is blocked, allow downloads for the page. The game shows a message in browsers without Canvas or File API support. Because it uses no external images, a photo can safely be included in the downloaded PNG without cross-origin canvas errors.
