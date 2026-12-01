# Privacy HQ: Holiday Edition (Android, Capacitor + GitHub Actions)

## Build the Android app on GitHub
1. Create a repository and upload everything in this folder to the `main` branch. Include the hidden `.github` folder and the `android-res` folder.
2. Open the **Actions** tab and run **Build Privacy HQ Android App** (it also runs on every push to `main`).
3. When it finishes, download from **Artifacts**:
   - `PrivacyHQ-debug-apk` (`app-debug.apk`, for installing directly on phones)
   - `PrivacyHQ-release-aab` (not signed yet, so it cannot go to Google Play as it is)

## Icon and splash screen
`android-res/` holds the launcher icons (all sizes, adaptive and round) and the splash screen made from the Privacy HQ icon. The workflow copies them into the Android project after `npx cap add android`. To change the icon, replace those files.

## Leaderboard
The app and the website share one leaderboard in the main folder:
`https://datagovernance.africa/privacy-hq/leaderboard.php`
The address is absolute, so the app works the same wherever its files are hosted (for example `/privacy-hq/app/`).
Upload the new `leaderboard.php` to `/privacy-hq/`. Company names are unique across both: the first device to claim a name keeps it.
