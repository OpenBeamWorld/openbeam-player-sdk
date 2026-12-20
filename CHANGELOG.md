# Changelog

## 0.2.0

- Added an opt-in `passive: true` viewer for live previews. The iframe declines hardware access and keyboard capture before loading. A compatible Cloud player disables input on each connection.
- Passive viewers reject showcase launches and fullscreen requests. Interactive mounts retain their previous behavior.

## 0.1.0

First release.

- `OpenBeamClient`: device sign-in, sessions (create, list, read, end), account, play time, simulators, showcase scenes.
- `OpenBeamPlayer`: mounts the OpenBeam Cloud player in an iframe; `state`, `relaunch` and `latency` events; keyboard lock for fullscreen.
- `openbeam-player.min.js`: the player for a `<script>` tag.
- Quickstart example app.
