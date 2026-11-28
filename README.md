# Zezo App Update Channel

This public repository is used only to distribute signed Android APK updates for `zezo_app`.

- The private source code remains in the private `router-app` repository.
- Releases will contain the installable APK only.
- `version.json` is the public update manifest read by the Android app.
- Android will always ask the device owner to approve installation. Updates are not installed silently.

No APK release is published yet. The first release will be published by the private repository's build workflow after the in-app updater is integrated and the existing signing identity is preserved.
