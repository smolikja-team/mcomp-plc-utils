# Changelog

## 2.0.0

* **Breaking:** requires Flutter 3.47 / Dart 3.13 or newer.
* **Breaking:** migrated from `package:flutter/material.dart` to
  `package:material_ui`.
* **Breaking:** Firebase 5 line (`firebase_auth` 7, `firebase_messaging` 17,
  `firebase_storage` 14, `cloud_firestore` 7): Firebase Android BoM 35
  (minSdk 24) and Firebase Apple SDK 13 (CocoaPods stay on 12.19.3). Apps
  must upgrade their own Firebase dependencies to the same major versions.
* **Breaking:** `flutter_local_notifications` 23: apps must compile against
  Android API 37 (`compileSdk = 37`) and use AGP 9.1.1 or newer.
* `CloudMessagingHelper.getToken` keeps returning the FCM registration token
  although `FirebaseMessaging.getToken` is deprecated, because the
  replacement (`register()` / `onRegistered`) returns the Firebase
  Installation ID instead.
* Upgraded `freezed` to 4 and regenerated code.

## 1.13.3

* `WebSocketController.requestStateUpdate` now queues device IDs when the
  WebSocket channel for the given PLC is not yet connected. Queued requests are
  merged (Set semantics, no duplicates) and flushed automatically once the
  connection is established via `_finalizeConnection`.
* `disconnect` and `disconnectAll` clear the pending queue for the affected PLCs.
* `ConnectionStatus` is now exported from the top-level library.
* Added `pendingStateRequestsFor(plcId)` (`@visibleForTesting`) for verifying
  queue state in tests.

## 0.0.1

* TODO: Describe initial release.
