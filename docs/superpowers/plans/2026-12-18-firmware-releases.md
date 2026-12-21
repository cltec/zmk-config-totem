# Persistent TOTEM Firmware Releases Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Keep successful default-branch firmware builds downloadable after Actions artifact expiry.

**Architecture:** Add one downstream job to the existing GitHub Actions workflow. It copies the current run's merged ZIP to a commit-tagged release using the built-in GitHub CLI.

**Tech Stack:** GitHub Actions, GitHub CLI, Bash, ZIP.

**Spec:** [Persistent TOTEM firmware downloads](../specs/2026-12-18-firmware-releases-design.md).

## Global Constraints

- Publish only after a successful `push` to `refs/heads/master`.
- Preserve the existing build pin, build matrix, and Actions artifact.
- Use `firmware-<full commit SHA>` and the built commit as the release target.
- Copy the merged Actions artifact byte for byte as `firmware.zip`.

## Review Focus

- A failing build, branch push, PR, manual dispatch, or tag push never publishes.
- Find the merged artifact in this run only. Missing, expired, corrupt, or incomplete firmware archives must fail before release creation.
- An existing release with a valid uploaded asset is a no-op; an interrupted draft or missing asset is completed without a duplicate release or blind replacement.
- Only the downstream job receives `contents: write`; give it `actions: read` for artifact access and use the workflow token.

### Task 1: Publish a verified archive

**Files:** Modify `.github/workflows/build.yml`. Use a temporary verification harness or an existing workflow test tool; do not add a local test framework.

**Input:** The `build` job's success and the current run's non-expired artifact named `firmware`. The current ZIP contains `totem_left-seeeduino_xiao_ble-zmk.uf2`, `totem_right-seeeduino_xiao_ble-zmk.uf2`, and `settings_reset-seeeduino_xiao_ble-zmk.uf2`.

**Output:** A release for `firmware-$GITHUB_SHA` with one downloadable `firmware.zip` asset.

- [ ] **RED:** Write and run acceptance checks covering the workflow's build dependency and event gate, and the publish command's behavior for a fresh release, a completed rerun, a partial draft, and an unavailable or incomplete archive. The current workflow fails the publish-job check. Use a real ZIP fixture and isolate remote writes in local checks.
- [ ] **Implement:** Add a publish job depending on `build`, with the exact push/ref gate and job-scoped `actions: read` and `contents: write`. Use `GH_TOKEN` from the workflow, list artifacts for `GITHUB_RUN_ID`, and download the merged ZIP through the artifact REST endpoint. Verify the ZIP and expect the three target UF2s. Create the release at the built SHA if absent; reuse it if present and finish any incomplete draft without replacing an already uploaded asset.
- [ ] **GREEN:** Rerun the acceptance checks. Validate workflow syntax and run `git diff --check`. Push a feature branch and inspect its GitHub Actions run: all existing build targets must pass, the publish job must skip, and the artifact must contain the three UF2s.
- [ ] **Commit and hand off:** Keep the change reviewable on a branch based on the working CI fix. After an authorized merge to `master`, verify the real push run, tag SHA, and release ZIP with `gh run view`, `gh release view`, and `gh release download`. Rerun the publish job and verify that the original release and asset are reused. Do not claim real release publication before this check.
