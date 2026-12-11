# TSC Inspections – Android app

A thin Android wrapper (Trusted Web Activity) around the Tucson Service Center
Digital Inspection Site: https://tucsonservicecenter.github.io/Digital/

The app opens the live site full-screen in Chrome's engine, so form updates
(new Revs in the Digital repo) reach tablets automatically. **This app only
needs rebuilding if the icon, name or web address changes.**

Saved records, the site PIN and offline caches are shared with Chrome on the
same tablet, because the app runs on Chrome.

## Installing on a tablet

1. On the tablet, open **Releases** for this repo and download the latest `TSC-Inspections-1.0.N.apk`.
2. Open the downloaded file. Allow "Install unknown apps" for Chrome or Files if asked.
3. Tap **Install**. The **TSC Inspections** icon appears on the home screen.

To update, install a newer APK the same way. It replaces the old one, and saved data stays.

The tablet needs **Google Chrome** installed and up to date.

## How it's built

- Every push to `main` (or **Actions > Build APK > Run workflow**) builds a signed APK and publishes it as a Release.
- The build signs with the key stored in these repository secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`.
- **Never lose the signing key.** Without it, tablets can't update the app; they'd have to uninstall it and install a new one.

## Full-screen verification

Android only hides the address bar if
`https://tucsonservicecenter.github.io/.well-known/assetlinks.json` lists this
app (`com.tucsonservicecenter.inspections`) and the key's SHA-256 fingerprint.
That file lives in the `TucsonServiceCenter.github.io` repo. If the address bar
shows up, check that file first.

## If the site ever moves

Edit `siteHost` and `launchUrl` in `app/build.gradle`, move the verification
file to the new domain, and push to rebuild.
