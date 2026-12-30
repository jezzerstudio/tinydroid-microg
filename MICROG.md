# microG in this fork

This is an unofficial, noncommercial fork of
[zhinea/tinydroid](https://github.com/zhinea/tinydroid). Upstream Tinydroid
deliberately has no Google services and nothing that pretends to be them.
This fork makes one exception, for one open-source package:
[microG GmsCore](https://github.com/microg/GmsCore), the free replacement
for Google Play services, which installs as `com.google.android.gms`.
No Google code is included in this repository; you install microG yourself
from its own releases.

## What the patch does

All of it is in `java/tinydroid/Pm.java`, the package manager:

1. **Visibility.** `com.google.android.gms`, when installed, is visible to
   every app — `getPackageInfo`, `getApplicationInfo`,
   `getInstalledPackages`, `getInstalledApplications`, and the
   package-existence checks behind them — whether or not the asking app may
   list installed packages. On a phone, Play services are visible the same
   way.
2. **Signature spoofing, the way custom ROMs do it.** When the installed
   `com.google.android.gms` package requests
   `android.permission.FAKE_PACKAGE_SIGNATURE` and declares a
   `fake-signature` value in its manifest meta-data (microG does both),
   the package manager reports that declared signature for it instead of
   the real signing certificate. This is what microG's Self-Check looks
   for, and what apps that verify the Play services signature compare
   against. It applies to that one package only.

## What it does not do

- **Play Integrity still does not pass.** Nothing here answers Play
  Integrity, SafetyNet attestation, or any anti-cheat check. Apps that
  require a Google-certified device, and Play-protected apps, still refuse
  to run. That is not a bug in this fork; it is out of scope on purpose.
- **microG does not run in the background.** Tinydroid runs one app at a
  time and nothing goes on behind it. Services that must stay alive —
  push notifications (FCM) above all — have nowhere to live while another
  app is open. Expect microG's settings and Self-Check to open, and apps
  to see Play services present with the expected signature; do not expect
  a phone-like, always-on Play services.
- **No Play Store.** The microG companion (`com.android.vending`,
  FakeStore) is not special-cased by this fork.
- Location, sensors, camera, Bluetooth, and telephony are absent in
  Tinydroid itself, so microG features built on them have no data source.
- The one-device-per-computer rule and the refusal to start in a virtual
  machine or container are upstream design and are unchanged.

## Trying it

Build as upstream describes in [docs/building.md](docs/building.md)
(`tools/dev/setup.sh`, `tools/dev/java.sh`, then
`cargo build --profile quick -p tinydroid`), start Tinydroid on a real
computer (it does not start in a VM), then install microG from its
[official releases](https://github.com/microg/GmsCore/releases), for
example with `adb connect localhost:5555` and `adb install <microG.apk>`.
Open microG Settings → Self-Check: the signature-spoofing line is the one
this fork exists to turn green.

## Licence

Unchanged from upstream: PolyForm Noncommercial License 1.0.0, see
[LICENSE](LICENSE) and [NOTICE](NOTICE), including the Required Notices.
Noncommercial use only; business use needs a paid licence from the
Tinydroid authors. microG itself is Apache-2.0.
