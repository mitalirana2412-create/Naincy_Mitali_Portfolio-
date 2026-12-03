# Mitali & Naincy Portfolio

A lightweight, responsive static portfolio site for Mitali Rana and Naincy Rahuja. The site uses plain HTML and CSS and has no build step or runtime dependencies.

## Preview locally

Open `index.html` in a browser, or start a simple local server from the repository root:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

1. Open **Settings → Pages** in the repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`, then save.
4. Wait for deployment to finish. GitHub will show the published URL in Pages settings.

No package install or build command is needed.

## Before public launch

- Confirm that `DSCF0323.JPG` is Mitali’s portrait and `IMG_8386.HEIC` is Naincy’s; switch the image paths in `index.html` if they are the other way around.
- HEIC images do not display in all browsers. Convert `IMG_8386.HEIC` to JPG or WebP and update its `src` in `index.html` for broad browser support.
- Add a direct, verified email, WhatsApp, or social profile link to the Connect section.
- Verify all Instagram work links and the linked portfolio.
