# MeshForge Lite Website — LithoCraft Studio integration (v2)

This package is prepared for the existing GitHub Pages repository `meshforge-lite/meshforge-lite.github.io`, which serves the website from the repository root.

## Files to publish
- `index.html` — complete updated website with the MeshForge Lite home page and the LithoCraft Studio product page.
- `assets/` — every existing website graphic plus the LithoCraft Studio icon and example images.

## What is included
- A **LithoCraft Studio** navigation link with its own icon, placed immediately to the right of the MeshForge Lite logo.
- A dedicated LithoCraft Studio page; it hides the MeshForge feature navigation and footer content while keeping the language and theme controls available.
- A clear **Back to MeshForge Lite** link at the top and bottom of the LithoCraft page.
- Photo Frame, Cylindrical Lithophane and Illuminated Photo Box sections with before/after and finished-shape examples.
- Image preparation and quality guidance, a four-step tutorial, and FAQ explanations.
- The 13 language choices used by the desktop app: English, Greek, Russian, German, Spanish, French, Italian, Portuguese, Chinese, Japanese, Turkish, Polish and Dutch. LithoCraft page copy and shared navigation/theme labels are translated for every listed language.
- A shared language/theme preference key (`meshforge-site-preferences-v1`) used by both views, with persistence in the browser and cross-tab updates.
- Functional Dark/Light styling across the home and LithoCraft pages.
- Anchor routing fixed so links such as `#litho-workflow` remain within LithoCraft instead of returning to the home page.

## Publish to the current repository
1. Open your local clone of `meshforge-lite/meshforge-lite.github.io`.
2. Make a backup copy of its current `index.html` and `assets` folder.
3. Copy this package's `index.html` into the repository root and replace the old `index.html`.
4. Copy this package's complete `assets` folder into the repository root and replace/merge the old `assets` folder. Keep the folder name exactly `assets`.
5. In GitHub Desktop, confirm that the changed files include `index.html` and the new `assets/lithocraft/` files.
6. Commit and Push to `main`.
7. Open the live site and hard-refresh with `Ctrl+F5` after GitHub Pages finishes publishing.

**Important:** Do not put these files inside `docs/`. The package is intentionally laid out with `index.html` and `assets/` at its top level to match the root-based publishing layout of the existing website repository.

## Local check
Open `index.html` directly in a modern browser to preview the two views. The site is static and needs no server or backend for these features.
