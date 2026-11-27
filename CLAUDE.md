# SamAB Face

Wear OS watch face (Watch Face Format) for a Galaxy Watch (SM-R920), sideloaded over Wi-Fi ADB with `./install.sh <watch-ip:port>`.

## Watch connection

- Keep the watch connected while edits are in progress, so each change can be installed without pairing again.
- At the end of every watch face change, ask the user whether they are happy with the edits and whether to disconnect the watch.
- When the user says to disconnect: run `~/Android/Sdk/platform-tools/adb disconnect` and `~/Android/Sdk/platform-tools/adb kill-server`, then remind them to turn off Wireless debugging on the watch (Settings > Developer options). If left on, it keeps the watch's Wi-Fi on all the time, drains the battery and makes the phone connection unstable.
- The watch's connect port changes; `adb mdns services` shows the current one. adb may list the watch twice (by IP and by mDNS name), so install with `adb -s <ip:port> install -r watchface/build/outputs/apk/debug/watchface-debug.apk` if `install.sh` reports "more than one device".

## Commits

- At the end of every task, commit and push everything, md files included (CLAUDE.md, docs/ specs and plans).

## Watch Face Format pitfalls (verified on the SM-R920, 2026-11-27)

- Validate with `java -jar ~/opt/wff/dwf-format-2-validator.jar 2 watchface/src/main/res/raw/watchface.xml`. It exits 0 even when it fails, so read the PASSED/FAILED line.
- `clamp()` and `max()` evaluate to 0 on the Samsung runtime: use plain arithmetic plus a `Condition` instead.
- Multiply before dividing in ranged-value formulas (`v * 100 / range`, not `v / range * 100`), or the result is 0.
- Transforms on `Line` `endX` and on `PartDraw` `width` did nothing; a `Transform` on a `RoundRectangle` `width` works.
- A `ColorOption` holds at most 5 colours. Themes use index 0 accent, 1 main text, 2 secondary text, 3 phone ring, 4 week fill; neutral greys are semi-transparent white.
- Icons are split into `name.png` (neutral layer) and `name_acc.png` (white, tinted with `tintColor="[CONFIGURATION.themeColor.0]"`).
- If an install fails with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, the debug signing key changed: uninstall, reinstall, then the user must pick the face and its providers again.
- The phone battery comes from the Thema app; it shows "--" when the Thema phone app is not connected (logcat `MobileBatteryComplicationService: isWatchConnected false`).
