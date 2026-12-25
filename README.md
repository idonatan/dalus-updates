# Dalus updates

This public repository holds one file, `latest.json`, with the number of the latest Dalus version.
The Dalus app reads it to tell whether a newer version is out. It holds no code and no user data.

- `version`: the version name shown in the app.
- `code`: the Android build number. The app offers an update when this is higher than the installed one.
- `date`: release date, `YYYY-MM-DD`.
- `notes`: one short line per language (`he`, `en`, `ru`, `es`).
- `url` (optional): an `https` link to the new version. Without it the app says to ask the creator.
- `sha256` (with `url`): the file's SHA-256. The app deletes a download that does not match.

## Download

The latest Dalus for Android is always at (one file for phones and for the Android emulator on a PC):
https://github.com/idonatan/dalus-updates/releases/latest/download/dalus.apk

Android will ask once to allow installing apps from the browser or file manager you use.
