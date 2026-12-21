# Electrical Maintenance Pro (PWA)

Industrial electrical maintenance CMMS. Single-page app, plain HTML/CSS/JavaScript, data stored in the browser (LocalStorage). Installable as an app and works offline after the first visit.

## Upload to GitHub and publish (GitHub Pages)
1. On github.com click **New repository**, name it e.g. `electrical-maintenance-pro`, keep it Public (free Pages needs Public), create it.
2. Click **uploading an existing file**, drag in ALL files and the `icons` folder from this folder (`index.html`, `sw.js`, `manifest.webmanifest`, `.nojekyll`, `README.md`, `icons/`), then **Commit changes**.
3. Go to **Settings -> Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, press Save.
4. After about a minute the app is live at `https://<your-username>.github.io/electrical-maintenance-pro/`.

## Install on phone or computer
- Android / Chrome / Edge: open the link, choose **Install app** (or menu -> Add to Home screen).
- iPhone / Safari: Share -> **Add to Home Screen**.

## Updating later
Replace `index.html` on GitHub. Also change `VERSION` in `sw.js` (for example `emp-v4.0.1`), otherwise phones keep the old cached copy.

## Notes
- Data stays only in that browser on that device. Different devices do not share data until a Firebase back end is added. Use the export buttons for backups.
- Chart.js is loaded from the jsDelivr CDN and cached for offline use after the first online visit.
