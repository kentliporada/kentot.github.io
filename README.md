# A Message for My Younger Siblings

A small, static message website for my younger siblings. It uses plain HTML, CSS, and JavaScript; there is no backend, build step, or database.

## Customize the crew

Open `script.js` and edit the `crew` array near the top. Add, remove, or rename entries there. Then update the matching message in the `messages` array.

## Run locally

Open `index.html` in a browser. For a local web server, run `py -m http.server 8000` from this folder, then visit [http://localhost:8000](http://localhost:8000).

## Publish with GitHub Pages

1. Create a new GitHub repository and add `index.html`, `styles.css`, `script.js`, and `README.md` to its root.
2. Push the files to the repository's `main` branch.
3. On GitHub, open the repository's **Settings**, then **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder, then click **Save**.
6. Wait for the Pages deployment to finish. GitHub will show the shareable site URL in the Pages settings.

The site is static, so anyone with the URL can use it. The check-in counter only lasts for the current page session and does not track visitors across devices.