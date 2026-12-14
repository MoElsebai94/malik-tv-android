# Malik-TV for Android TV (Xiaomi TV Stick)

A private family IPTV player. This page holds only the Android TV application. It contains no IPTV account: you add your own on first open.

Works on Android TV and Google TV devices with Android 5.1 or newer (Xiaomi TV Stick, Mi Box and similar). The app runs entirely on the stick: no computer has to stay on.

The file is `malik-tv.apk`, under **Releases > Latest** on this page. Direct link:

```
https://github.com/MoElsebai94/malik-tv-android/releases/latest/download/malik-tv.apk
```

## If an AI agent (Claude) is installing this for you

Written for Claude running on a MacBook that is on the same Wi-Fi as the stick. A session that runs in the cloud cannot reach a stick at home: it must be the Claude app on the Mac itself.

The steps below are complete; nothing else on this page needs to be run. Ask the person before you start. If a step fails, look it up under "If a step fails" below; if it is not there, stop and tell the person what the step printed.

### Part 1: the person, on the stick, with the remote

An agent cannot do these. Ask the person to do them and to read you the IP address.

1. **Settings > Device Preferences > About**: go down to **Build** and press OK seven times, until "You are now a developer!" shows. (On Google TV sticks: **Settings > System > About > Android TV OS build**.)
2. Go back one screen, open **Developer options**, switch on **USB debugging**. If there is also **Network debugging**, **Wireless debugging** or **ADB debugging**, switch that on too.
3. **Settings > Network & Internet**: open the connected Wi-Fi and read the **IP address** (for example `192.168.1.50`).
4. Keep the TV on, on the stick's home screen, remote in hand: a question will appear on the TV in Part 2.

### Part 2: the agent, on the Mac

Replace `192.168.1.50` everywhere with the address the person read out.

1. Check that the Mac reaches the stick. It must show replies, not "timeout".
   ```bash
   ping -c 3 192.168.1.50
   ```
2. Check whether `adb` is on the Mac.
   ```bash
   command -v adb || ls ~/platform-tools/adb
   ```
   If neither is found and the Mac has Homebrew:
   ```bash
   brew install --cask android-platform-tools
   ```
   If there is no Homebrew, ask the person, then take Google's own copy (about 15 MB) into the home folder:
   ```bash
   curl -fL -o ~/Downloads/platform-tools.zip https://dl.google.com/android/repository/platform-tools-latest-darwin.zip
   ```
   ```bash
   unzip -oq ~/Downloads/platform-tools.zip -d ~ && ~/platform-tools/adb version
   ```
   In that case write `~/platform-tools/adb` wherever the steps below say `adb`.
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
5. Connect to the stick.
   ```bash
   adb connect 192.168.1.50:5555
   ```
   The first time, the TV shows "Allow USB debugging?". Tell the person to tick **Always allow from this computer** and choose **OK** with the remote. macOS may also ask whether the terminal or Claude may find devices on the local network: the person answers **Allow**.
6. Check the connection. The line for the stick must end in `device`.
   ```bash
   adb devices
   ```
7. Install. It must print `Success`.
   ```bash
   adb -s 192.168.1.50:5555 install -r ~/Downloads/malik-tv.apk
   ```
8. Open the app on the TV.
   ```bash
   adb -s 192.168.1.50:5555 shell monkey -p local.malik.tv -c android.intent.category.LEANBACK_LAUNCHER 1
   ```
9. Check that it is running. This must print a number.
   ```bash
   adb -s 192.168.1.50:5555 shell pidof local.malik.tv
   ```
10. Disconnect.
    ```bash
    adb disconnect 192.168.1.50:5555
    ```
11. Tell the person: the TV shows "Add your IPTV account". They type the server address, username and password from their IPTV provider themselves, with the remote (OK on a field opens the keyboard). Do not ask for or type those details. The first load of films, series and channels takes a few minutes.

### If a step fails

| What you see | What to do |
|---|---|
| `ping` gets no reply | The Mac and the stick are not on the same Wi-Fi, or the address is wrong. Ask the person to read the address again and to check both are on the same network (not a guest network). |
| `adb connect` says `Connection refused` | Debugging is not on. Ask the person to open Developer options again, switch USB debugging (and Network debugging, if present) off and on, then restart the stick and retry. |
| `adb connect` says `Operation timed out` or `No route to host` | Same as the `ping` case; also allow the "local network" question on the Mac (System Settings > Privacy & Security > Local Network). |
| `adb devices` shows `unauthorized` | The question on the TV was not answered. Ask the person to look at the TV and choose OK. If nothing shows: `adb disconnect`, then `adb connect` again. |
| `adb devices` shows `offline` | Run `adb kill-server`, then repeat steps 5 and 6. |
| Install says `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | An older Malik-TV from another build is on the stick. Ask the person first (its saved account is erased), then `adb -s 192.168.1.50:5555 uninstall local.malik.tv` and repeat step 7. |
| Install says `INSTALL_FAILED_INSUFFICIENT_STORAGE` | The stick is full. Ask the person to remove an app in Settings > Apps, then repeat step 7. |
| Step 9 prints nothing | Run step 8 again and ask the person whether Malik-TV is on the TV. If it opens and closes, stop and report that. |
| The checksum does not say OK | Delete both downloaded files, repeat steps 3 and 4 once. If it still fails, stop. |

Do not switch off Play Protect, do not root the stick, and do not change any other setting on the stick or the Mac to get past a failure.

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
- **A film plays with no sound:** some films and channels carry only Dolby (AC3) sound, which this Android version cannot play. Open the player's options (the three dots) and try another audio track; if there is none, pick another version of the same title (the same film is often listed several times).
- **Discover and Kids ratings** need a TMDB key, typed in Settings > Discover (TMDB). The app works without it.
- **Update:** repeat the install; your account and settings are kept.
- **Remove:** Settings > Apps > Malik-TV > Uninstall.

## Source and licence

Malik-TV is based on [nodecast-tv](https://github.com/technomancer702/nodecast-tv) and is licensed under the GNU General Public License v3.0 (see `LICENSE`). The source code of this Android application is `Malik-TV-Android-source.zip`, next to the app file under **Releases > Latest**. The app includes hls.js (Apache-2.0).
