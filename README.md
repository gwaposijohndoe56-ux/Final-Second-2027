# The Final Second — New Year 2027

A cinematic New Year countdown for **January 1, 2027 at 00:00:00 Philippine Time (UTC+8)**. The original experience includes an escalating countdown, choreographed fireworks, sound controls, replay and rehearsal features, wish/intention cards, and a 3D Infinity Gauntlet snap sequence.

## Project files

- `index.html` is the GitHub Pages entry point. It rebuilds the original HTML experience from five compressed text payloads (`site-payload-1.txt` through `site-payload-5.txt`). The split exists only to make text-only GitHub uploads possible; the browser reconstructs the original page at runtime.
- `manopla_infinito_3d_model.glb` is **intentionally not included** in this upload. Add that model file to the repository root, beside `index.html`, using this exact filename. The original page already references that relative path. Until you add it, the countdown and fireworks can run, but the 3D Gauntlet model will not appear.
- `.github/workflows/pages.yml` contains the GitHub Pages deployment workflow. It deploys the repository root when commits are pushed to `main`.

## Enable GitHub Pages

In the repository, open **Settings → Pages → Build and deployment**, then set **Source** to **GitHub Actions**. The workflow will deploy on the next push to `main`. Follow the deployment status in the **Actions** tab.

## Runtime requirements

The site is static and designed for GitHub Pages. It loads Three.js and web fonts from public CDNs, so visitors need an internet connection. Use a modern browser with the Web APIs needed for gzip decompression and WebGL.

## 3D model attribution

“Manopla Infinito 3D Model” by **Gothic_404** (Sketchfab), licensed under **CC BY 4.0**. Preserve the attribution when redistributing the model.
