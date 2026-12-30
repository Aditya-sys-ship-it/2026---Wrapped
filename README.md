# Our 2026 Wrapped

A free, mobile-first interactive year recap website. Open `index.html` in a browser to preview it.

## Personalise later
- Photos: put image files in `assets/photos/`, then set each `src` in the `memories` array in `index.html` (for example `assets/photos/memory-1.jpg`).
- Captions: edit the `caption` values in that same array.
- Song: put your audio file in `assets/` (for example `assets/our-song.mp3`) and set the audio element to `<audio id="audio" src="assets/our-song.mp3" preload="none"></audio>`.
- Letter: edit the text inside the element with `id="letterBody"`.

## Publish free with GitHub Pages
1. Create a free GitHub account if you do not already have one.
2. Create a public repository named `2026-wrapped`.
3. Upload `index.html`, `README.md`, and the `assets` folder.
4. In repository Settings → Pages, choose deploy from the `main` branch and `/ (root)`.
5. GitHub will provide a public website URL after deployment.

No paid hosting or framework is required. Music starts only after a visitor taps play because mobile browsers restrict autoplay.
