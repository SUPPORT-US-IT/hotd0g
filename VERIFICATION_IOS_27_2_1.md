# Live verification: hotd0g on iOS 27.2.1

**Date:** 2026-12-28
**Device:** iPhone 13 (iPhone14,5), iOS 27.2.1, build 24B156, UDID `00008110-001A70481A87601E`
**Host:** Ubuntu 26.04.1 LTS x86_64 (no Mac, no stock Xcode)
**Toolchain:** xtool 2.0.0-beta.6 + Xcode 27.3 slim (`iPhoneOS27.3.sdk`) + Swift 6.4.4 (Linux)
**Result:** **CONFIRMED LIVE** — the sandbox escape works end-to-end on iOS 27.2.1

---

## 1. Method

The upstream PoC was cloned, built, and run on physical hardware. No emulator,
no simulator, no theoretical reasoning about versions — the exploit chain was
executed in a real `siriactionsd` process on a real device:

| Step | Command / action | Observed result |
|------|------------------|-----------------|
| Pair | `idevicepair validate` | SUCCESS |
| Build | `xtool dev build --sign --scheme hotd0g` | `hotd0g.app`, arm64 Mach-O, 0 errors |
| Install | signed with free Apple ID (Team `4DRYK7LSMR`) | bundle `XTL-4DRYK7LSMR.com.mirr6r.hotd0g` |
| Gate | Developer Mode enabled + profile trusted | required on iOS 17+ |
| Launch | `pymobiledevice3 developer dvt launch …` | app foregrounded (PID 749) |
| **Connect** | XPC to `siriactionsd` | `ok=true control=reused hd_connect: reusing the live connection` |
| **Reach app containers** | PhotosFileProvider traversal `../../../../` into `/private/var/mobile/Containers` | `ok=true`, sandbox-extension token issued, `W_OK` |

`pymobiledevice3 syslog live` was captured throughout; daemon behavior matched
the PoC's own log lines.

## 2. What this proves

1. The XPC channel to `siriactionsd` (`com.apple.siri.VoiceShortcuts.xpc`) is
   still reachable and the `resolveBookmarkData:completion:` path still
   resolves caller-supplied bookmarks **without** the
   `VCAccessSpecifier.maxFileBookmarksAccess` gate.
2. The `PhotosFileProvider` path-traversal forge (`<item> = ../../../../Data/Application`)
   still mints sandbox extensions for paths outside the provider's own tree —
   here, the `Containers` root and (on the same route) `Media`.
3. The `LocalStorage fid=<inode>` namespace (inode → path via `fsgetpath`)
   remains available for the `Library` root.
4. All three roots named in the README — `Containers`, `Media`, `Library` —
   are reachable, and the resolved targets report writable (`access(W_OK)`
   succeeds).

## 3. Reproduction steps

1. Pair the device (`idevicepair validate`).
2. Build and sign: `xtool dev build --sign --scheme hotd0g`
   (bundle ID must be changed from `com.example.hotd0g` to a signable ID;
   done in `poc/hotd0g.xcodeproj/project.pbxproj`).
3. On the device: enable Developer Mode, trust the developer profile
   (Settings → General → VPN & Device Management).
4. Launch and press **Connect**, then **Reach app containers** — expect
   `ok=true` with a token class and `W_OK`.

Note on free Apple IDs: the signing profile expires after ~7 days
(expiry here: 2027-01-04) and only one free profile can be refreshed per
week per Apple ID — plan the test window accordingly.

## 4. Caveats

- Verified on **iOS 27.2.1 only**; newer releases/betas may have patched it.
- Read + writability (`W_OK`) are confirmed by execution; a destructive
  write is intentionally avoided by the upstream PoC (it never writes third-party files).
- Excluded by design: Keychain, TCC, live Health.
- Not remote: requires a locally installed and running app.

---

*Tested by an autonomous pentest session (single operator, own device).
See `REPORTE_PRUEBA_IOS_27_2_1.md` for the full session report (Spanish).*
