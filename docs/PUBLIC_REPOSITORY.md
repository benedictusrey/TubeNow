# Public repository policy

The public TubeNow repository is the visitor and release surface. It contains
the product explanation, screenshots and artwork, license, public release
notes, checksums, security guidance, and downloadable installers.

The implementation source stays in a separate private source repository. The
public repository does not include private application source, filter
snapshots, verification harnesses, build-only material, recovery backups, or
maintainer workflows. Public documentation describes behavior a visitor can
use. It does not describe the internal machinery that creates that behavior.

This is an intentional source boundary, not a missing-file error. It allows the
public release to explain installation, platform choice, local data, release
assets, and observable limitations without publishing TubeNow's distinctive
engineering work.

## Public release contents

- README, platform guidance, security guidance, and contribution instructions;
- release notes, changelog, license, and high-level roadmap;
- screenshots, branding, icons, and other product artwork;
- eight platform-labelled ZIP packages and SHA-256 checksums in GitHub
  Releases;
- behavior-level descriptions of playback, Shields, tray controls, fullscreen,
  sign-in, and optional downloads.

## v1.0.0 release scope

The v1.0.0 public release contains Electron and Tauri packages for Windows x64,
macOS universal, Linux x86_64, and Linux ARM64. It excludes Windows ARM64
packages for both shells. Do not attach an ARM64 Windows artifact to this
release or describe that target as supported in public documentation.

Public artwork follows the same boundary: it may show user-facing states, but
it should use qualified claims and must not contain fixed runtime metrics,
private engine names, internal command names, or implementation diagrams.

## Private source contents

- shared renderer and Electron and Tauri source;
- protection rules, filter material, engine snapshots, and update inputs;
- fullscreen, tray, taskbar, download, and host-integration implementation;
- test harnesses, build scripts, release automation, and recovery snapshots;
- local profiles, cookies, logs, credentials, and downloaded media.

The public repository may describe what these features do for visitors. It must
not publish their source code, internal selectors, command names, bridge
interfaces, rule-loading details, update schedules, or private build switches.

Do not add a copy of the private development folder directly to a public
repository. Use the release page for installers and checksums, and use the
issue tracker for user-facing bug reports.
