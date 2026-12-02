# Tama Keeper

A free, retro-styled Tamagotchi collection tracker designed for iPhone Safari.

## Included
- Owned collection and wishlist
- Device photos (resized in the browser)
- Model, generation, color, condition, acquired date
- Purchase price and estimated value
- Search and sorting
- JSON backup and restore
- Offline caching after the first online visit

## Important: where your data lives
Collection data and photos are stored in the browser's local storage on the device. They are not uploaded to a server. This means:
- Use **Back up collection** regularly and save the JSON file in iCloud Drive or another safe place.
- Clearing Safari website data, removing the installed web app, or changing devices can remove access to the local data.
- To move to another device, open the app there and use **Restore backup**.

## Put it online for free with GitHub Pages
An iPhone can only install a web app from a secure HTTPS website. GitHub Pages offers free static hosting.

1. Sign in or create a free account at https://github.com.
2. Create a new **public** repository, for example `tama-keeper`.
3. Upload all files from this folder to the repository's top level: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, and `icon-512.png`.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch **main**, folder **/(root)**, then Save.
7. Wait for GitHub Pages to publish. Your address will look like `https://YOUR-USERNAME.github.io/tama-keeper/`.

## Install on iPhone
1. Open the published HTTPS address in **Safari** (not an in-app browser).
2. Tap the Share button.
3. Scroll and choose **Add to Home Screen**.
4. Keep the suggested name or change it to Tama Keeper, then tap **Add**.

Open it from the new Home Screen icon. After the first load, the app shell is cached for offline use.

## Customize
Open `index.html` in a text editor to change the app title, colors, labels, or fields. If you change cached files, update the cache name in `sw.js` (for example, `tama-keeper-v2`) so installed copies fetch the new version.

This is a fan-made tracker and is not affiliated with or endorsed by Bandai.
