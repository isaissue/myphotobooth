# My Photobooth

A Korean-style photo booth you can use anytime, anywhere: pick a frame, take timed selfies, choose your favourites, decorate them and save a 4×6 in print. Made for UK customers as an affordable alternative to Korean photo booths.

隨時隨地影韓式大頭貼：揀相框、自動倒數影相、揀最靚嘅相、裝飾，再存成 4×6 吋相。

![Front page](screenshots/front-page.png)

## Features

- **Booth-style pages**: the front page is the booth itself. Tap the door to enter, then follow the LOOK HERE → CHOOSE HERE → DECORATE HERE screens.
- **Frames**: 1–4 photos, portrait or landscape. Upload your own frame (PNG with see-through windows) or download a blank template to design one.
- **Shooting**: 5-second countdown, then 10 seconds between shots. You take 2 extra photos and keep your favourites. You can also upload photos one at a time.
- **Choose**: drag any photo into any spot of the frame, swap spots, or reset.
- **Decorate, one photo at a time**: 12 filters, skin smoothing, brighten, rosy glow, slim face, big eyes, nose and mouth adjustment, hand-drawn stickers, frame colours and patterns, circle frames, pen and hollow pen, and text in 5 fonts.
- **4×6 in output at 300 dpi**: photo strips print two side by side on one sheet.
- **Album**: saved photos stay in the browser, ready to export, print or delete. The album page includes a guide to printing in the UK.
- **English / 繁體中文 (Cantonese)** switch.
- **Installable app version** (PWA) in the [`app`](app/) folder.

| Choose a frame | Choose photos | Decorate | Album |
|---|---|---|---|
| ![](screenshots/choose-frame.png) | ![](screenshots/choose-photos.png) | ![](screenshots/decorate.png) | ![](screenshots/album.png) |

## Project structure

```
index.html        Website version (booth front page, bottom bar, album)
favicon.png
app/              Phone app version (installable PWA)
  index.html
  manifest.webmanifest
  sw.js           Offline support
  icon-*.png
screenshots/      Images used in this README
.nojekyll         Tells GitHub Pages to serve the files as they are
```

Everything runs in the browser. There is no server and no build step, and photos never leave the user's device.

## Publish it with GitHub Pages (free)

1. Sign in at [github.com](https://github.com) and click **New repository**. Name it `my-photobooth`, set it to **Public**, and click **Create repository**.
2. On the new repository page, click **uploading an existing file**. Drag in **everything inside this folder**, including the `app` and `screenshots` folders and the `.nojekyll` file, then click **Commit changes**.
   - On a Mac, press `Cmd + Shift + .` in Finder to show hidden files like `.nojekyll`.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, then choose branch **main**, folder **/ (root)**, and click **Save**.
4. Wait a minute or two, then refresh the page. Your links will be:
   - Website: `https://<your-username>.github.io/my-photobooth/`
   - App: `https://<your-username>.github.io/my-photobooth/app/`

The camera only works on an `https://` address, and GitHub Pages provides that automatically.

### Install the app on a phone

Open the **app** link on the phone, then:
- **iPhone (Safari)**: tap Share → **Add to Home Screen**.
- **Android (Chrome)**: tap the ⋮ menu → **Install app**.

### Updating later

Upload the changed files to the repository again (same names) and commit. GitHub Pages updates within a few minutes. For the app, change the cache name in `app/sw.js` (for example `my-photobooth-v2` → `my-photobooth-v3`) so installed copies pick up the new version.

## Notes

- Automatic face finding (used by the beauty tools) and the fonts load from the internet. Without a connection, the beauty tools fall back to tapping the eyes, nose and mouth by hand.
- The album is stored only in the browser on that device. Export photos to keep them permanently.

## Credits

Created by [isaissue](https://github.com/isaissue).
