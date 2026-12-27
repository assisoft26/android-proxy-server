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

## Implementation Summary

- `gradle/libs.versions.toml`:
  - `minSdk` lowered from `26` to `23`.
  - Netty pinned to `4.1.142.Final` with a comment explaining that Netty 4.2
    requires `LongAdder` (Android API 24+).
  - Added `desugarJdkLibs = "2.1.5"` and the `desugar-jdk-libs` library alias
    for `com.android.tools:desugar_jdk_libs`.
- `app/build.gradle.kts` and `proxycore/build.gradle.kts`:
  - Enabled `isCoreLibraryDesugaringEnabled = true` in `compileOptions`.
  - Added `coreLibraryDesugaring(libs.desugar.jdk.libs)` so `java.time` and
    `CompletableFuture` work on Android 6.0.
- `proxycore/src/main/java/com/hect0x7/proxy/core/internal/ProxyRuntime.kt`:
  - Replaced Netty 4.2 `MultiThreadIoEventLoopGroup` + `NioIoHandler` with
    Netty 4.1 `NioEventLoopGroup`.
  - Keep Netty on the 4.1.x line while Android 6.0 support is required; do not
    upgrade to 4.2.x without replacing Netty or providing an Android-compatible
    desugaring strategy for `LongAdder`.
- `app/src/main/java/com/hect0x7/proxy/ProxyService.kt`:
  - Guarded notification channel creation to Android 8.0+ (API 26).
  - Replaced the platform notification builder with `NotificationCompat.Builder`.
  - Replaced `stopForeground(STOP_FOREGROUND_REMOVE)` with
    `ServiceCompat.stopForeground(...)`.
  - Kept the `java.time` log timestamp because core library desugaring provides
    it on API 23.
- All AI-touched source/build sections carry English `AI-assisted change`
  comments explaining their purpose.

## Documentation Changes

- The fork notice in `README.md` was proofread for spelling and grammar, and
  the matching subtitle, "About This Fork" section, and license attribution
  were added to `README.zh-CN.md`.
- This is a documentation-only change and requires no version bump or release
  tag per `AGENTS.md`.

## Status

| Step | Status |
| --- | --- |
| Handoff document and `AGENTS.md` link | Completed |
| Netty 4.1 compatibility | Completed |
| `ProxyService` API 23 compatibility | Completed |
| `minSdk 23` and core library desugaring | Completed |
| README fork notice proofread and translated to Chinese | Completed |
| GitHub Actions verification | Blocked: no workflow runs were created for this fork repository |
| Manual Android 6.0 device/emulator smoke test | Pending; requires a device or emulator owner |

## Verification Notes

- Per `AGENTS.md`, do not run Gradle builds or tests locally. Validation happens
  in `.github/workflows/android-apk.yml` after pushing to `master`.
- Before reporting success, wait for the GitHub Actions run for the latest
  commit on `master` to finish successfully.
- As of the implementation push, the GitHub Actions API reported zero workflow
  runs for this repository. The repository is a fork, so Actions may need to be
  enabled in its GitHub settings (or started manually with `workflow_dispatch`)
  before CI can verify the commit. No CI success has been observed yet.
- Manual smoke test on an Android 6.0 device or emulator should cover:
  - Launching the app and granting no special permissions.
  - Starting HTTP and SOCKS5 listeners.
  - Seeing the foreground notification (legacy notification without a channel).
  - Proxying HTTP and HTTPS `CONNECT` traffic.
  - Turning both listeners off and confirming the service stops.

## Next Steps

1. Enable/start GitHub Actions for the repository if needed and wait for the
   workflow run on the latest `master` commit to finish. Fix any build or test
   failures and push follow-up commits.
2. Run the manual Android 6.0 smoke test above and record the result in this
   document.
3. If future work upgrades Netty, keep Android 6.0 compatibility in mind:
   Netty 4.2.x cannot replace 4.1.x while API 23 is supported without an
   alternative for `java.util.concurrent.atomic.LongAdder`.
