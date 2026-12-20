# Changelog

All notable changes to this project are documented in this file. The format
is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.15] - 2026-12-20

### Changed

- Pulses of freshly started alerts are drawn at 12 frames a second instead of
  30, which looks the same for the slow wave and takes less than half of the
  CPU time while a pulse runs.

## [0.2.14] - 2026-12-19

### Fixed

- The window is redrawn only when its picture changes: on input, new data, a
  changed status line or while something animates. An idle map used to be
  redrawn 30 times a second and kept a few per cent of a CPU core busy.

## [0.2.13] - 2026-11-12

### Changed

- Alerts are read from the site's HTTP snapshot, polled every 10 seconds,
  instead of the WebSocket session, whose connection tokens the site's page
  no longer provides.
- Targets are not requested: the site switched its target display off, so the
  map shows region alerts only until targets are available again.

## [0.2.12] - 2026-10-31

### Fixed

- Targets work again after the site began publishing them on the WebSocket as
  rendered SVG scenes (`~s2:` packets), which carry no readable rows. The
  program now fetches the site's HTTP snapshot every 10 seconds instead and
  ignores the scene packets.

## [0.2.11] - 2026-10-23

### Added

- A notice appears when a newer release exists. The program checks GitHub at
  start and once a day; clicking or tapping the notice opens the release page.
  `ALARMMAP_NO_UPDATE_CHECK` turns the check off on the desktop.

## [0.2.10] - 2026-10-23

### Fixed

- Targets work again after the site moved its snapshots to the `~5:` packed
  format inside an `{n: ...}` envelope.

## [0.2.9] - 2026-10-22

### Fixed

- Targets work again after the site moved its snapshots to the `~4:` packed
  format inside an `{r: ...}` envelope.

## [0.2.8] - 2026-10-22

### Added

- Regions whose air alert has no red level are drawn yellow, as on the
  original map, with a softer fill and glow than the red ones.

### Changed

- The glow around alert regions is narrower.

## [0.2.7] - 2026-10-21

### Added

- Street names along the roads from tile zoom 12, in the original map's
  upper-case style, placed only where they fit without overlapping other
  labels.

### Fixed

- Targets are shown again after the site moved them to a private channel,
  subscribed through the site's authorization endpoint and renewed every few
  minutes, and began sending snapshots in a packed text form.

## [0.2.6] - 2026-10-20

### Fixed

- The map zooms in as far as the original map does, at every window size.
  The limit used to depend on the window and stopped one level short.

## [0.2.5] - 2026-10-19

### Added

- The status line turns yellow when the site pauses its target feed, saying
  so instead of reporting zero targets, and when no target update has arrived
  for longer than the site's snapshot lifetime. On Android only the dot
  changes colour.

### Fixed

- Banderol targets show as cruise missiles instead of attack drones.
- Targets with an icon the program does not know count as unknown instead of
  attack drones; their icon names are written to the log.

## [0.2.4] - 2026-10-18

### Added

- A small hidden surprise.

## [0.2.3] - 2026-10-18

### Fixed

- Alerts no longer go stale for half a minute after an update the program
  cannot read: it fetches the full alert state at once, as the site does. An
  update sent as a JSON string is now read, an update missing its order or
  with an odd region entry still applies what it can, and a late update no
  longer rolls back a newer one.
- A target, heat cell or track ID the program cannot read no longer drops the
  whole target snapshot: only that entry is left out, and fields the site
  may add later are ignored.

## [0.2.2] - 2026-10-18

### Changed

- The APK and the AppImage are about 2 MB smaller: the bundled region
  geometry is stored more compactly.

## [0.2.1] - 2026-10-18

### Changed

- The Android app runs on Android 7.0 and newer instead of 8.0.
- Region geometry comes with the program, prepared at build time, instead of
  being downloaded and triangulated on the first start: the map appears
  without a network connection and starts faster.

### Fixed

- The Android app no longer hangs on start on some phones while it
  triangulates region outlines.
- The Android app no longer closes without a word when started offline, nor
  shows an empty window when opened again after that.

## [0.2.0] - 2026-10-18

### Added

- Experimental Android app, released as an APK for 64-bit ARM phones with
  Android 8.0 or newer: live data, one-finger panning, pinch zoom, and tapping
  a target for its name and path.

### Changed

- The map redraws several times faster after panning and zooming: region and
  basemap geometry stays on the GPU instead of being sent again each time.

## [0.1.2] - 2026-10-18

### Changed

- The target summary panel is only as wide as its content.
- Target markers are smaller on the whole-country view and grow to full size
  when zooming in.

## [0.1.1] - 2026-10-18

### Changed

- Zooming out to the minimum zoom brings the map back to the middle of the
  window.
- The heat layer is drawn at the site's opacity of 0.5.

### Removed

- The yellow halo under target markers.

### Fixed

- Resizing the window with the mouse no longer freezes the desktop on the
  NVIDIA driver. The window is created without multisampling, which made the
  driver stall the GPU.

## [0.1.0] - 2026-10-18

### Added

- Live map of air raid alerts and aerial targets from map.ukrainealarm.com.
- Targets classified by kind as on the site, with unidentified ones counted
  separately, and a summary panel of current targets.
- Heat trails of target movement.
- Pan and zoom, with detailed region outlines when zoomed in.
- OpenFreeMap basemap with GeoNames place names.
- Hovered targets show their name and the path flown since start; targets
  animate in and out.
- Window icon.
- Installable, relocatable build and an x86-64 AppImage.

[Unreleased]: https://github.com/ashevchuk/alarmmap/compare/v0.2.15...HEAD
[0.2.15]: https://github.com/ashevchuk/alarmmap/compare/v0.2.14...v0.2.15
[0.2.14]: https://github.com/ashevchuk/alarmmap/compare/v0.2.13...v0.2.14
[0.2.13]: https://github.com/ashevchuk/alarmmap/compare/v0.2.12...v0.2.13
[0.2.12]: https://github.com/ashevchuk/alarmmap/compare/v0.2.11...v0.2.12
[0.2.11]: https://github.com/ashevchuk/alarmmap/compare/v0.2.10...v0.2.11
[0.2.10]: https://github.com/ashevchuk/alarmmap/compare/v0.2.9...v0.2.10
[0.2.9]: https://github.com/ashevchuk/alarmmap/compare/v0.2.8...v0.2.9
[0.2.8]: https://github.com/ashevchuk/alarmmap/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/ashevchuk/alarmmap/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/ashevchuk/alarmmap/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/ashevchuk/alarmmap/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/ashevchuk/alarmmap/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/ashevchuk/alarmmap/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/ashevchuk/alarmmap/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/ashevchuk/alarmmap/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/ashevchuk/alarmmap/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/ashevchuk/alarmmap/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/ashevchuk/alarmmap/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/ashevchuk/alarmmap/releases/tag/v0.1.0
