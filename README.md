# BAJI Welfare Charitable Trust — GitHub Pages

## Deploy
1. Create a GitHub repository and upload **all files and folders** from this project.
2. Keep the default branch named `main`.
3. In **Settings → Pages**, choose **GitHub Actions** as the build/deployment source.
4. Push the files. The included workflow publishes the site automatically.

## Add photos or other image assets
Drop image files (`.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`, `.gif`, `.svg`) directly into the repository's **top-level/root** beside `index.html`. You do not need to edit HTML or write folder paths. On the next push, GitHub Actions regenerates `assets-manifest.json`, and new root-level images are automatically added to the Gallery.

The seven photos supplied for this version are already in the root:
- `founder.jpg`
- `ration-distribution.jpg`
- `children-food-program.jpg`
- `family-support.jpg`
- `health-camp.jpg`
- `education-event.jpg`
- `water-distribution.jpg`

Existing site imagery is stored separately in `assets/` and referenced with GitHub-Pages-safe relative paths. The website does not depend on root-absolute paths, so it also works when hosted as a project site at `https://username.github.io/repository/`.

## Notes
- Keep `index.html`, `asset-loader.js`, `assets-manifest.json`, `favicon.svg`, `generate-assets.mjs`, and `.github/` in place.
- If you replace one of the seven featured photos, keep its filename unchanged. For new photos, any supported image filename works and it will be picked up automatically for the Gallery.
