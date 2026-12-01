# Plant 30
A free, offline-capable, iPhone-friendly family plant diversity tracker. No account, analytics or external dependencies.

## Publish free on GitHub Pages
1. Create a new **public** GitHub repository called `plant30`.
2. Upload all files in this folder to the repository root (not the ZIP itself).
3. In repository **Settings → Pages**, choose **Deploy from a branch**, **main**, **/(root)**, and save.
4. Open `https://YOUR-USERNAME.github.io/plant30/` in Safari on iPhone.
5. Safari Share → **Add to Home Screen** → Add. Open it once online before using offline.

## Data and scoring
Data is stored locally per device in localStorage, so profiles on different phones do **not** sync. Export regular backups from **Manage & backup**. Weekly tracking resets automatically on Monday in the phone's local timezone; history remains. Herbs/spices default to quarter points, adjustable in Scoring. Foods are counted by their listed names: this is a practical diversity tracker, not an authoritative ZOE scoring system. Some related forms (e.g., tofu/soybeans, smoked paprika/paprika, red/green lentils) are separate entries; avoid counting the same underlying plant twice if you want strict species diversity.

## Updating
Upload replacement files and bump the `CACHE` version in `sw.js` to refresh installed offline assets.
