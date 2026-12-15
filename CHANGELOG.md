# Changelog: Meteor Match for SailfishOS

Newest first. The watch versions are on the `main` branch.

## Unreleased

- LICENSE carries the full GPL-3.0 text; the notice is in the README.
- The desktop file's sandbox comment names dconf, where the game is
  saved since 1.1.0.
- CHANGELOG, README Credits, review hints brought up to date;
  tests/test_static.py.

## 1.2.0 (2026-10-14)

- Title screen with cover art on every start and before every new game;
  the result screen shows the art dimmed to half.
- Jolla Store listing and assets in `store/`.

## 1.1.0 (2026-10-06)

- Pure QML: one noarch package for every SailfishOS device from 3.4 up,
  run by `sailfish-qml`. The saved game moves to dconf; a game saved by
  1.0.0 is not carried over.

## 1.0.0 (2026-10-05)

- First SailfishOS version of the 1.0 watch game: the board keeps the
  watch proportions and the view grows to the tall screen; the cover
  shows the board; sandboxed with no permissions.
