# Android 6.0 Compatibility Handoff

This is an internal engineering document. It records the work needed to lower
the app's minimum Android version from Android 8.0 (API 26) to Android 6.0
(API 23), so that a fresh clone can continue without the original chat history.

## Goal

- Lower `minSdk` from `26` to `23` while keeping `compileSdk`/`targetSdk` at `36`
  and keeping the current AndroidX/Compose versions.
- Preserve existing proxy behavior and UI.
- Keep every change small, documented, and verified through GitHub Actions.

## Why API 23 Is the Practical Floor

- `androidx.compose.ui` `1.11.4` and `androidx.activity` `1.13.0` require
  `minSdk 23`.
- Lowering below API 23 would require downgrading Compose to `1.9.x` and
  Activity to `1.11.x`; Android 4.4 would additionally require replacing the
  Compose UI entirely. That is out of scope for this migration.
- The remaining API-level issues for API 23 are small:
  - Netty 4.2 uses `java.util.concurrent.atomic.LongAdder` directly, which is
    unavailable on API 23. The proxy core therefore uses Netty 4.1, which
    detects Android and falls back to `AtomicLong`.
  - Notification channels and the channel-based `Notification.Builder`
    constructor require API 26.
  - `Service.stopForeground(int)` requires API 24.
  - `java.time` requires API 26 and `java.util.concurrent.CompletableFuture`
    requires API 24; both are covered by enabling Android core library
    desugaring.
- APIs used by the app that already work on API 23:
  - `PendingIntent.FLAG_IMMUTABLE` (API 23).
  - `Context.getSystemService(Class)` (API 23).
  - Battery optimization APIs are already guarded by
    `Build.VERSION.SDK_INT >= Build.VERSION_CODES.M`.
  - `ContextCompat.startForegroundService` falls back to `startService` on
    API < 26, and the service still calls `startForeground`.

## Code Comment Convention For This Work

- All new or modified code sections must have comments explaining the change
  without requiring prior project knowledge and must clearly mark the section
  as AI-assisted.
- This repository currently has English comments/code, so new comments are in
  English.
- Documentation is English by default; user-facing Markdown changes need a
  matching `.zh-CN.md` file per `AGENTS.md`.

## Planned Changes

1. Record this handoff document and link it from `AGENTS.md`.
2. Use Netty 4.1 and its `NioEventLoopGroup` API so Android 6 does not need
   `LongAdder`.
3. Make `ProxyService` compatible with API 23:
   - Guard notification channel creation to API 26+.
   - Build the notification with `NotificationCompat.Builder`.
   - Replace `stopForeground(STOP_FOREGROUND_REMOVE)` with
     `ServiceCompat.stopForeground`.
4. Set `minSdk = "23"` and enable core library desugaring with
   `com.android.tools:desugar_jdk_libs` in the app and proxycore modules.
5. Update this document with implementation and verification status.

## Status

| Step | Status |
| --- | --- |
| Handoff document and `AGENTS.md` link | Completed |
| Netty 4.1 compatibility | Completed |
| `ProxyService` API 23 compatibility | Pending |
| `minSdk 23` and core library desugaring | Pending |
| GitHub Actions verification | Pending |
| Manual Android 6.0 device/emulator smoke test | Not available; to be done by a device owner |

## Verification Notes

- Per `AGENTS.md`, do not run Gradle builds or tests locally. Validation happens
  in `.github/workflows/android-apk.yml` after pushing to `master`.
- Before reporting success, wait for the GitHub Actions run for the latest
  commit on `master` to finish successfully.
- Manual smoke test on an Android 6.0 device or emulator should cover:
  - Launching the app and granting no special permissions.
  - Starting HTTP and SOCKS5 listeners.
  - Seeing the foreground notification (legacy notification without a channel).
  - Proxying HTTP and HTTPS `CONNECT` traffic.
  - Turning both listeners off and confirming the service stops.

## Next Steps

1. Update `ProxyService.kt` for notification and foreground-service
   compatibility.
2. Implement `minSdk 23` and core library desugaring.
3. Scan the diff, commit, and push each logical change.
4. Check the GitHub Actions run for the final pushed commit and update this
   document with the result.
