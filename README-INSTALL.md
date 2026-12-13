# Run Logger — Android APK

**App:** Delivery Run Logger v2.4
**Package:** `com.runlogger.app`
**Built:** 12 December 2026
**File:** `RunLogger-v2.4.apk`

---

## What this is

A proper Android app version of the Run Logger. Same app you already use, but
installed like a normal app instead of copying two files into a folder.

- Works **completely offline** — no internet needed, ever
- No server, no login, no accounts
- Your run data stays **on your phone only**
- Can be shared with anyone by sending them the APK file

---

## How to install (for you and your colleagues)

1. **Get the APK onto the phone.** WhatsApp it to yourself, email it, or copy it
   over USB/Bluetooth. Any way works.
2. **Tap the file** on the phone.
3. Android will say *"For your security, your phone is not allowed to install
   unknown apps from this source."* Tap **Settings**.
4. Turn on **Allow from this source** (the toggle for whichever app you opened
   the APK from — Files, WhatsApp, Gmail, etc.).
5. Tap **Back**, then **Install**.
6. If Play Protect warns *"Unsafe app blocked"*, tap **More details** →
   **Install anyway**. This is normal for any app not from the Play Store.

The app appears on the home screen as **Run Logger** with a green clock icon.

---

## ⚠️ Important — bringing your existing data across

The APK stores its data **separately** from the version you've been using in a
folder. Your history will **not** appear automatically.

**Do this once, before you stop using the old one:**

1. Open your **current** Run Logger (the folder version, in Chrome).
2. Tap **Backup / Export** and save the backup file.
3. Install and open the new **Run Logger** app.
4. Tap **Restore / Import** and pick that backup file.
5. Check your runs are all there.

After that, use the app version from then on.

---

## Updating later

New versions install **over the top** — your data is kept, you don't reinstall.
This only works because every future build is signed with the same key. Keep the
`keys/runlogger-release.jks` file safe; without it, updates can't install over
the existing app and everyone would have to uninstall first (losing data).

---

## What was changed for the app version

The web app was not modified in substance — it is the same v2.4 code. Three
packaging changes were needed:

1. **Email hand-off** — Android apps can't just navigate to a `mailto:` link the
   way a browser can. The email button now explicitly asks Android to open the
   mail app, and falls back to the old behaviour if that fails.
2. **Manifest `<queries>` block** — Android 11+ hides other apps unless declared.
   Added so the app is allowed to see and use Gmail/Outlook/SMS.
3. **Launcher icons + app name** — proper adaptive icon in the app's green, with
   a clock, at all five screen densities.

Everything else — the run logging, weekly view, day names, clients, backup
format — is untouched.

---

## Technical notes (for rebuilding)

Build directory: `~/build/runlogger-apk/`
- `runlogger/www/` — the web app files (copied from the original, original untouched)
- `runlogger/android/` — the generated Android project
- `keys/runlogger-release.jks` — signing keystore (password in `keys/keystore-password.txt`)
- `build-apk.sh` — one-command rebuild
- `make_android_icons.py` — regenerates launcher icons

Rebuild: `~/build/runlogger-apk/build-apk.sh`

The original app at
`~/.hermes/profiles/coder/workspace_android_single/index.html` was **never
modified** — verified by MD5 before and after (`17a6a5f7f189c5291c21fdf6219039f8`).
