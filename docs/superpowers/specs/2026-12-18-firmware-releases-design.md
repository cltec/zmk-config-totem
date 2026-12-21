# Persistent TOTEM firmware downloads

A successful push build on `master` should publish the existing `firmware.zip` to GitHub Releases. The ZIP keeps the left, right, and reset UF2s together and remains downloadable after the Actions artifact expires. One release per built commit also makes it possible to find older builds.

## Approaches

- **Automatic release from a successful `master` push (chosen):** no separate tagging step; each published build has a commit-specific download.
- **Release only when someone pushes a version tag:** fewer releases, but keeping a permanent copy becomes a manual step again.

## Behavior

- Keep the existing build workflow pin, matrix, and Actions artifact. PRs, branch pushes, and manual runs can still build, but do not publish.
- Publish only after the reusable build succeeds, including merging its uploaded artifacts. Copy its existing ZIP without rebuilding or repacking it.
- Use `firmware-<full commit SHA>` as the tag and target the exact built SHA. A rerun reuses the release and preserves a successfully uploaded ZIP; it can complete a partial publish.
- Only the publish job receives release-write permission. Firmware versions, board settings, and the keymap are unchanged.
