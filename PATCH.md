# FULL patch on hms_room_kit

This repository is CodeFactoryKW's copy of
[100mslive/100ms-flutter](https://github.com/100mslive/100ms-flutter) (MIT), used
by the FULL student app as a git dependency pinned to one commit
(`path: packages/hms_room_kit`).

Branch `full/camera-mic-only` starts at upstream `3a330316` ("Upgrade sdk versions
and add changes in changelog", 2026-04-13), the commit where
`packages/hms_room_kit/pubspec.yaml` first reads `version: 1.2.1`.

## The changes

`packages/hms_room_kit/lib/src/common/utility_functions.dart`:

- `Utilities.getPermissions()` requests and requires **camera and microphone only**.
  Upstream also requests Bluetooth (iOS), Bluetooth connect and Phone (Android).
  A private lesson needs neither, and each extra prompt is one more refusal
  between the student and the teacher. A permanently denied camera or
  microphone still opens the app settings, as upstream.
- `Utilities.checkPermissions()` checks the same two.

`packages/hms_room_kit/pubspec.yaml`: `share_plus: ^12.0.1` → `^13.0.0`. share_plus 12
pins `win32 ^5` and the app's `package_info_plus 10` needs `win32 ^6`, so the two
could not resolve together. 13.0.0's only breaking change is that win32 bump
(and higher minimum Flutter/Dart/iOS 13, all of which the app already meets);
the kit's one call, `Share.share` in `share_link_option.dart`, is unchanged.

Nothing else differs from upstream. When 100ms ships a fix the app needs, rebase
this branch onto the new upstream tag and keep the change above.
