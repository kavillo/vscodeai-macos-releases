# vscodeai for macOS - release downloads

This repository holds only release downloads for the macOS build of vscodeai.
The application reads `vscodeai-macos-version.json` from the latest release and
installs `vscodeai-macOS.zip` after verifying its SHA-256.

Source and documentation live in the vscodeai project; the app is built with
`tools/build-app.sh` and published with `tools/release.sh` from there.
