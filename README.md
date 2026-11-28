# Stillwater · Apnea Trainer

A phone-friendly web app for **dry** static apnea training: CO₂ and O₂ tables, weekly max tests, a goal you set yourself, belly-breathing practice, live heart-rate analysis (Bluetooth or Garmin file import) and shareable Instagram progress cards.

> **Dry training only.** Never practise breath-holds in water, and never alone in water. Stop if you feel dizzy, tingling or get tunnel vision.

## Put it online with GitHub Pages

1. Create a new **public** repository on GitHub, e.g. `stillwater`.
2. Click **Add file → Upload files** and drag in everything from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md` and the `icons` folder). Commit.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. After a minute your app is live at `https://<your-username>.github.io/stillwater/`.

## Install it on your phone

- **Android (Chrome):** open the link → menu ⋮ → **Install app** / **Add to Home screen**.
- **iPhone (Safari):** open the link → Share → **Add to Home Screen**.

It then opens full-screen like a normal app and works offline after the first visit.

## Heart rate

- **Bluetooth (live):** works in Chrome on Android, Windows and Mac over HTTPS (GitHub Pages is HTTPS). On the watch: heart-rate widget → hold MENU → Options → Broadcast Heart Rate. Note: some Garmin watches only broadcast over ANT+, which browsers can't receive; a Bluetooth chest strap always works. iPhone browsers don't support Web Bluetooth (the Bluefy browser does).
- **Garmin file import (any device):** record a Yoga/Cardio activity on the watch during your session, then on connect.garmin.com use *Export Original* (.zip/.fit) or *Export to TCX* and import it in the Heart rate card.

## Your data

Everything is stored in your browser on that device (localStorage). Use **Export & share → Download JSON backup** and **Restore from backup** to move it between devices.

## Updating

Replace `index.html` with a new version and bump `VERSION` in `sw.js` (e.g. `stillwater-v2`) so phones pick up the update.
