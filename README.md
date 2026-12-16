# Kenya Driving Theory Practice

Offline web app with 300 multiple-choice questions for the Kenyan driving theory test.

## Publish on GitHub Pages
1. Create a new repository (for example `kenya-theory`) and upload all files in this folder to the root.
2. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
3. After a minute the app is live at `https://<user>.github.io/kenya-theory/`.

## Install on iPhone
Open the link in Safari > Share > "Add to Home Screen". The app then opens full screen and works offline.
Progress is stored on the phone only.

## Updating questions
Edit `questions.js` (or the source JSON files and rebuild), then raise the `CACHE` name in `sw.js`
(for example `ke-theory-v2`) so phones fetch the new version.
