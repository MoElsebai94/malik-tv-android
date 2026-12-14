# Malik-TV for Android TV (Xiaomi TV Stick)

A private family IPTV player. This page holds only the Android TV application. It contains no IPTV account: you add your own on first open.

Works on Android TV and Google TV devices with Android 5.1 or newer (Xiaomi TV Stick, Mi Box and similar). The app runs entirely on the stick: no computer has to stay on.

The file is `malik-tv.apk`, under **Releases > Latest** on this page. Direct link:

```
https://github.com/MoElsebai94/malik-tv-android/releases/latest/download/malik-tv.apk
```

## If an AI agent (Claude) is installing this for you

The agent must run on a computer that is on the same Wi-Fi as the stick. A session that runs in the cloud cannot reach a stick at home: use the Claude app on a Mac or PC in the house, or install by hand (next section).

The steps below are complete; nothing else on this page needs to be run. Ask the person before you start, and stop if any step fails.

1. Ask the person to do this on the stick with the remote (an agent cannot do it):
   - **Settings > Device Preferences > About**: press OK on **Build** seven times, until "You are now a developer" shows.
   - **Settings > Device Preferences > Developer options**: switch on **USB debugging** (on some sticks also **Network debugging** / **ADB debugging**).
   - **Settings > Network & Internet**: open the connected Wi-Fi and read the **IP address** (for example `192.168.1.50`).
2. Check that `adb` is on the computer.
   ```bash
   adb version
   ```
   If it is missing, on a Mac with Homebrew:
   ```bash
   brew install --cask android-platform-tools
   ```
   On Windows or without Homebrew, ask the person before downloading Google's "SDK Platform-Tools" from `https://developer.android.com/tools/releases/platform-tools`.
3. Download the app and the checksum list into Downloads.
   ```bash
   curl -fL -o ~/Downloads/malik-tv.apk https://github.com/MoElsebai94/malik-tv-android/releases/latest/download/malik-tv.apk
   ```
   ```bash
   curl -fL -o ~/Downloads/SHA256SUMS.txt https://github.com/MoElsebai94/malik-tv-android/releases/latest/download/SHA256SUMS.txt
   ```
4. Check the download. It must print `malik-tv.apk: OK`. Stop if it does not.
   ```bash
   cd ~/Downloads && shasum -a 256 --ignore-missing -c SHA256SUMS.txt
   ```
5. Connect to the stick (replace the address with the one from step 1).
   ```bash
   adb connect 192.168.1.50:5555
   ```
   The TV shows "Allow USB debugging?": the person chooses **Always allow from this computer** and **OK** with the remote. Then check that the stick is listed as `device` (not `unauthorized`).
   ```bash
   adb devices
   ```
6. Install.
   ```bash
   adb -s 192.168.1.50:5555 install -r ~/Downloads/malik-tv.apk
   ```
   It must print `Success`.
7. Open it.
   ```bash
   adb -s 192.168.1.50:5555 shell monkey -p local.malik.tv -c android.intent.category.LEANBACK_LAUNCHER 1
   ```
8. Disconnect.
   ```bash
   adb disconnect 192.168.1.50:5555
   ```
9. Tell the person: the TV shows "Add your IPTV account". They type the server address, username and password from their IPTV provider themselves, with the remote. Do not ask for or type those details.

## Installing by hand, on the stick only

1. On the stick, install **Downloader** (by AFTVnews) from Google Play.
2. **Settings > Device Preferences > Security & restrictions > Unknown sources**: allow **Downloader**.
3. Open Downloader and type this address, then **Go**:
   ```
   https://github.com/MoElsebai94/malik-tv-android/releases/latest/download/malik-tv.apk
   ```
4. Choose **Install**, then **Open**.
5. Add your IPTV account.

Malik-TV then sits with the other apps on the stick's home screen.

## Good to know

- **One screen at a time.** The IPTV account plays on one device at once.
- **First open takes a few minutes:** the app loads the provider's whole list of films, series and channels onto the stick once.
- **Profiles:** "Who's watching?" offers Malik-TV and Malik-TV Kids.
- **Sound:** some films and channels carry only Dolby (AC3) sound, which this Android version may play without sound. Pick another version of the title if that happens.
- **Discover and Kids ratings** need a TMDB key, typed in Settings > Discover (TMDB). The app works without it.
- **Update:** repeat the install; your account and settings are kept.
- **Remove:** Settings > Apps > Malik-TV > Uninstall.

## Source and licence

Malik-TV is based on [nodecast-tv](https://github.com/technomancer702/nodecast-tv) and is licensed under the GNU General Public License v3.0 (see `LICENSE`). The source code of this Android application is `Malik-TV-Android-source.zip`, next to the app file under **Releases > Latest**. The app includes hls.js (Apache-2.0).
