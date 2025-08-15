# Contributing to PixelCore OS

Thank you for contributing to PixelCore OS.

## Target Branch

- Active development targets the **`17-QPR2`** branch (Android 17 QPR2) across ROM repositories.
- Some repositories intentionally stay on `main` or hardware-specific branches (for example `17-QPR2-caf-sm8350`, `17-QPR2-caf`, `17-QPR2-legacy-um`). Check each repository's default branch before opening a pull request.

## Commit Guidelines

- Use clear, scoped commit subjects (e.g., `SystemUI: Fix expandable brightness slider crash`, `manifest: Track ... on 17-QPR2`).
- Keep unrelated changes in separate commits.
- Preserve original `Author`, `Co-authored-by:`, and `SPDX-FileCopyrightText` headers when porting upstream commits.
- Sign off every commit you author:

  ```bash
  git commit -s
  ```

  This adds the required `Signed-off-by: Name <email>` trailer.

## Submitting Pull Requests

1. Rebase cleanly on the repository's default branch.
2. Verify your change builds (or passes relevant tests) and include concise test notes in the PR description.
3. Never commit secrets, API tokens, private signing keys, or local build-server overrides.

## Device Bring-up & Maintainership

Refer to `README.mkdn` in [PixelCore-OS/manifest](https://github.com/PixelCore-OS/manifest) for `AndroidProducts.mk`, `pixelcore_<codename>.mk`, GMS tier flags, and About Device property conventions.
