# Closet organiser

A small wardrobe app: add your clothes with photos, sort them, build outfits, and keep a wishlist and Pinterest links. It installs on Android, iPhone, iPad and computers, and works offline.

## Put it on your phone

**iPhone or iPad:** open the link in Safari, tap Share, then **Add to Home Screen**. Open it from the new icon *before* you add any clothes, because the Safari version and the Home Screen version keep separate closets.

**Android:** open the link in Chrome and tap **Install**, or open the menu and choose **Add to Home screen**.

Open it once while you're online. After that it works without a connection.

## Your clothes stay with you

Everything you add is stored on your own device. There are no accounts, and nothing is uploaded. That also means nobody else has a copy, so use **Customise > Save a backup** now and then. **Restore from a file** brings everything back, or moves it to a new phone.

## Hosting

These are plain files with no build step. In the repository, go to **Settings > Pages**, choose **Deploy from a branch**, then **main** and **/ (root)**.

If you change any file, also change `VERSION` at the top of `sw.js`, so installed copies pick up the update. Tap the **i** in the top corner of the app to see which version a phone has. People who have the app open online see **Update ready** and can tap **Refresh**. Otherwise they get it the next time they open the app.

Fonts are Figtree and Marcellus, under the SIL Open Font License (see `font-licences.txt`).
