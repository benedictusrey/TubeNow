# Contributing to TubeNow

The public repository is focused on the visitor experience, releases, and
documentation. User-facing improvements are welcome when they preserve the
public source boundary and the product's independent relationship with
YouTube.

## Useful public contributions

- **Report a user-facing bug.** Include the TubeNow version, shell, operating
  system, architecture, YouTube route, and a short reproduction sequence.
- **Improve documentation.** Corrections to the README, platform guide,
  security notes, release notes, and roadmap are useful.
- **Test a release.** Report whether sign-in, playback, fullscreen, tray
  controls, Shorts, external links, or optional downloads behave as expected.
- **Suggest a product improvement.** Describe the problem and its context, not
  only the feature requested.

## Source boundary

The public repository does not contain the TubeNow implementation source. The
shared renderer, Electron shell, Tauri shell, protection work, and private
release tooling stay in a separate private repository.

Do not upload source copies, filter material, test harnesses, recovery
snapshots, local profiles, cookies, credentials, or downloaded media to a
public issue or pull request. Public documentation may describe observable
behavior, but not private implementation details.

## Filing a useful issue

Include:

1. TubeNow version and shell;
2. operating system and architecture;
3. whether the session was signed in;
4. the YouTube page or route involved;
5. the expected result, actual result, and whether a clean restart changed it.

Screenshots and short recordings help with layout, fullscreen, taskbar, and
tray issues. Remove account names, cookies, watch history, tokens, and private
paths before attaching them.

## Security reports

Do not post credentials, private profiles, exploit details, or sensitive account
information in a public issue. Follow [SECURITY.md](SECURITY.md) for the
reporting boundary.

## License

Respect the project license and the licenses of the dependencies named in the
public release notes. Public contributions are reviewed for scope, privacy,
and compatibility with the release surface.
