# MINT – Merge Indian Notes Together

A rupee merge puzzle by Weave Solutions. Slide coins and notes, merge two of the same into the next one: ₹1 → ₹2 → ₹5 → ₹10 → … → ₹2000 → ₹1L → ₹1Cr.

Single-page PWA, fully offline, no backend, no data leaves the phone.

## Files
| File | Purpose |
|---|---|
| index.html | The whole game (HTML + CSS + JS) |
| manifest.json | PWA install info |
| sw.js | Offline support |
| version.json | Update check — bump together with `APP_VERSION` in index.html and `CACHE` in sw.js |
| privacy.html | Privacy policy (needed for Play Store) |
| images/ | App icons |

## Put it on GitHub
1. Create a repo named `mint` and upload all files (keep the `images` folder).
2. Settings → Pages → Deploy from branch `main` / root.
3. Because weavesolution.com is your custom domain, it will open at **https://weavesolution.com/mint/**.

## Releasing a new version
1. Change `APP_VERSION` in index.html, `CACHE` in sw.js and `version.json` to the same new number (e.g. 1.0.1).
2. Upload. Older copies will show a "New version available → Update" bar.

## Google Play (personal account)
1. Open https://www.pwabuilder.com, enter `https://weavesolution.com/mint/`, choose **Android → Generate package**.
   Package ID suggestion: `com.weavesolution.mint`. Keep the signing key file safe — you need it for every update.
2. PWABuilder gives you an `.aab` and an `assetlinks.json`.
3. Put `assetlinks.json` in your **website repo** at `.well-known/assetlinks.json` and add an empty file named `.nojekyll` at that repo's root (otherwise GitHub Pages hides the `.well-known` folder). Check it opens at https://weavesolution.com/.well-known/assetlinks.json — without this, the app shows a browser address bar.
4. Play Console → create app → Testing → **Closed testing** → upload the `.aab`, add 12+ testers (aim for 15–20), share the opt-in link.
5. After 14 days with 12+ testers opted in, apply for production access.
6. Privacy policy URL: https://weavesolution.com/mint/privacy.html — Content rating: all ages, no ads, no data collected.
