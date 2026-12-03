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

## Photo compatibility note

The Mitali portrait is `DSCF0323.JPG`. The Naincy portrait in the repository is `IMG_8386.HEIC`; many browsers do not display HEIC images on websites. If the photo does not appear in your browser, convert it to JPG or WebP, upload the converted file to this repository, and change the Naincy image `src` in `index.html` to that filename. Until then, the page displays a designed initials fallback instead of a broken-image icon.

## Before launch

- Confirm that each portrait is assigned to the correct person and replace either image if needed.
- Add a direct, verified email, WhatsApp, or social profile link to the Connect section.
- Verify all Instagram work links and the linked portfolio.
