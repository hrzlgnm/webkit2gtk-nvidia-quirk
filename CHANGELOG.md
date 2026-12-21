# Changelog

All notable changes to `webkit2gtk-nvidia-quirk` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This changelog is auto-generated from commits that modify this crate.

## [2.4.0](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/compare/webkit2gtk-nvidia-quirk-v2.3.0...webkit2gtk-nvidia-quirk-v2.4.0) (2026-12-21)


### Features

* gate Hyprland DMABUF disable on caller-supplied WebKitGTK version ([#61](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/issues/61)) ([a7f5833](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/commit/a7f5833f11e990c36190b6807eab4117014523c9))


### Bug Fixes

* drop sccache custom manager covered by built-in extraction ([#36](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/issues/36)) ([fab5cc3](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/commit/fab5cc38245ea8fb1e272ea0255669df26dc2df4))
* **release:** don't publish release on failure to allow rebuilds ([#38](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/issues/38)) ([b46177e](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/commit/b46177e3441efccb78d17745e0a98b04576ba1ce))

## [2.3.0](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/compare/webkit2gtk-nvidia-quirk-v2.2.0...webkit2gtk-nvidia-quirk-v2.3.0) (2026-10-19)


### Features

* skip workarounds when a workaround env var is already set ([01b78b3](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/commit/01b78b347c51e8ae895fd69c76e29e86879f0203))
* skip workarounds when a workaround env var is already set ([01b78b3](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/commit/01b78b347c51e8ae895fd69c76e29e86879f0203))

## [2.2.0](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/compare/webkit2gtk-nvidia-quirk-v2.1.2...webkit2gtk-nvidia-quirk-v2.2.0) (2026-09-18)


### Features

* publish crate automatically on release, then flip draft live ([#19](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/issues/19)) ([f3134f5](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/commit/f3134f5b509b32152dd37dd4bb6aff93da13c44f))
* skip workarounds when a workaround env var is already set ([#22](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/issues/22)) ([06cc8af](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/commit/06cc8af9feea18ded8d1c254bc747b9a4dfff759))


### Bug Fixes

* detect release-please commits in CI skip check ([#21](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/issues/21)) ([b2d7faa](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/commit/b2d7faa3b5129166e1551caa86425bdfb3d4eeb9))

## [2.1.2](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/compare/webkit2gtk-nvidia-quirk-v2.1.1...webkit2gtk-nvidia-quirk-v2.1.2) (2026-09-13)


### Bug Fixes

* disable explicit sync on strict compositors (KDE Plasma/KWin) even with egl-wayland2 ([#12](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/issues/12)) ([d583120](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/commit/d5831203e5003829148b9854acd375edade2e5a1))

## [2.1.1](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/compare/webkit2gtk-nvidia-quirk-v2.1.0...webkit2gtk-nvidia-quirk-v2.1.1) (2026-09-13)


### Bug Fixes

* align SPDX identifiers with MIT LICENSE ([#2535](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/issues/2535)) ([769c2e6](https://github.com/hrzlgnm/webkit2gtk-nvidia-quirk/commit/769c2e64cfc20fb657a5c145fe5c48cb32f5b623))

## [Unreleased] [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v2.1.0...HEAD)

### Fixed

- Align SPDX identifiers with MIT LICENSE (#2535) ([#2535](https://github.com/hrzlgnm/mdns-browser/pull/2535))

## [2.1.0] - 2026-08-25 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v2.0.0...webkit2gtk-nvidia-quirk-v2.1.0)

### Added

- Add env-var debug trace to webkit2gtk-nvidia-quirk (#2524) ([#2524](https://github.com/hrzlgnm/mdns-browser/pull/2524))

### Changed

- *(webkit2gtk-nvidia-quirk)* Bump webkit2gtk-nvidia-quirk to 2.1.0

## [2.0.0] - 2026-08-18 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.4.3...webkit2gtk-nvidia-quirk-v2.0.0)

### Added

- Make workaround diagnostic output opt-in (verbose arg) (#2481) ([#2481](https://github.com/hrzlgnm/mdns-browser/pull/2481))

### Changed

- *(webkit2gtk-nvidia-quirk)* Bump webkit2gtk-nvidia-quirk to 2.0.0

### Fixed

- *(webkit2gtk-nvidia-quirk)* Disable WebKit DMABUF renderer on Hyprland (#2480) ([#2480](https://github.com/hrzlgnm/mdns-browser/pull/2480))

## [1.4.3] - 2026-08-17 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.4.2...webkit2gtk-nvidia-quirk-v1.4.3)

### Fixed

- Borderless on tiling Wayland, working buttons on non-tiling (#2475) ([#2475](https://github.com/hrzlgnm/mdns-browser/pull/2475))

## [1.4.2] - 2026-08-15 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.4.1...webkit2gtk-nvidia-quirk-v1.4.2)

### Fixed

- *(webkit2gtk-nvidia-quirk)* Scope explicit sync workaround to hyprland (#2471) ([#2471](https://github.com/hrzlgnm/mdns-browser/pull/2471))

## [1.4.1] - 2026-08-09 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.4.0...webkit2gtk-nvidia-quirk-v1.4.1)

### Fixed

- *(webkit2gtk-nvidia-quirk)* Detect NVIDIA driver without /sys/module or XDG_SESSION_TYPE (#2448) ([#2448](https://github.com/hrzlgnm/mdns-browser/pull/2448))

## [1.4.0] - 2026-08-01 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.3.0...webkit2gtk-nvidia-quirk-v1.4.0)

### Added

- Replace generate_changelog.py with git-cliff (#2311) ([#2311](https://github.com/hrzlgnm/mdns-browser/pull/2311))

- *(webkit2gtk-nvidia-quirk)* Skip wayland workaround when egl-wayland2 is active (#2350) ([#2350](https://github.com/hrzlgnm/mdns-browser/pull/2350))

### Changed

- Add CHANGELOG.md with automated maintenance (#2308) ([#2308](https://github.com/hrzlgnm/mdns-browser/pull/2308))

## [1.3.0] - 2026-04-08 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.2.1...webkit2gtk-nvidia-quirk-v1.3.0)

### Changed

- Use sysfs instead of udev for GPU detection (#2083) ([#2083](https://github.com/hrzlgnm/mdns-browser/pull/2083))

## [1.2.1] - 2026-04-07 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.2.0...webkit2gtk-nvidia-quirk-v1.2.1)

### Changed

- Use default options quick start example (#2082) ([#2082](https://github.com/hrzlgnm/mdns-browser/pull/2082))

## [1.2.0] - 2026-04-07 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.1.0...webkit2gtk-nvidia-quirk-v1.2.0)

### Added

- Webkit2gtk-nvidia-quirk: check primary gpu (#2070) ([#2070](https://github.com/hrzlgnm/mdns-browser/pull/2070))

## [1.1.0] - 2026-04-06 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.0.3...webkit2gtk-nvidia-quirk-v1.1.0)

### Added

- Improve webkit2gtk nvidia workaround (#2069) ([#2069](https://github.com/hrzlgnm/mdns-browser/pull/2069))

## [1.0.3] - 2026-04-06 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.0.2...webkit2gtk-nvidia-quirk-v1.0.3)

### Changed

- Clarify the issues webkit2gtk has with nvidia drivers (#2068) ([#2068](https://github.com/hrzlgnm/mdns-browser/pull/2068))

## [1.0.2] - 2026-04-05 [compare](https://github.com/hrzlgnm/mdns-browser/compare/webkit2gtk-nvidia-quirk-v1.0.1...webkit2gtk-nvidia-quirk-v1.0.2)

### Changed

- Add README to webkit2gtk-nvidia-quirk crate (#2067) ([#2067](https://github.com/hrzlgnm/mdns-browser/pull/2067))

## [1.0.1] - 2026-04-05

### Added

- Create webkit2gtk-nvidia-quirk crate (#2064) ([#2064](https://github.com/hrzlgnm/mdns-browser/pull/2064))
