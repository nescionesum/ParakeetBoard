# ParakeetBoard

Personal, non-commercial fork of [FUTO Keyboard](https://github.com/futo-org/android-keyboard)
that adds NVIDIA Parakeet voice input (via sherpa-onnx) with a downloadable model list.
Not affiliated with FUTO. FUTO's code is under the FUTO Source First License 1.1.

This repo holds only the changes (`parakeetboard.patch`) and a GitHub Actions workflow.
The workflow downloads FUTO's source at a pinned commit, applies the patch, builds a
signed APK, and attaches it to a GitHub Release.

## Install with Obtainium

Add this repo's URL in Obtainium. It picks up the APK from the latest Release.

## Making a new build

Any change to `parakeetboard.patch` pushed to `main` starts a build (or use
"Run workflow" on the Actions tab). The Actions tab shows progress; the APK appears
under Releases as `v0.1.<run number>` when it finishes (roughly 20 to 40 minutes).

## Signing

Releases are signed with a private key stored in the `KEYSTORE_B64` Actions secret.
Every release must use the same key or Android refuses the update.

See `PARAKEETBOARD.md` inside the patch for what changed and known limitations.
