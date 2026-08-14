# TubeNow roadmap

This document lists possible future work. It is not a promise about the
current release and does not change the v1.0.0 product contract.

## Current foundation

TubeNow provides a focused desktop window for official YouTube playback,
persistent sign-in, local Shields, tray controls, status information, standard
fullscreen shortcuts, Shorts navigation, and optional user-requested
downloads. Electron is the recommended default; Tauri is the lighter alternate
shell for systems with a suitable webview.

## Possible next steps

- a calmer subscriptions view with optional chronological ordering;
- lightweight chapter and transcript tools;
- keyboard-first navigation that respects YouTube's own shortcuts;
- clearer diagnostics for playback, protection status, and memory pressure;
- more platform-native packaging and accessibility work;
- a redesigned audio-focused mode only after its media lifecycle meets the
  reliability bar for a separate release decision.

## Product boundaries

- Keep official YouTube playback and account controls recognizable.
- Keep local protection understandable from the user's point of view.
- Do not collect viewing history, credentials, or TubeNow analytics.
- Keep installers labelled by platform and architecture.
- Treat YouTube changes as an external dependency and prefer small, reversible
  product changes.

Suggestions belong in the public issue tracker. Describe the problem first and
separate a product idea from a guarantee about the current release.
