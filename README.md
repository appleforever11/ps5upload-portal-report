# PS5Upload on a PlayStation Portal — evidence

Material for the feature request "use the PlayStation Portal as a Remote Play
player for jailbroken PS5s" in [phantomptr/ps5upload](https://github.com/phantomptr/ps5upload).
`ISSUE.md` is the text of that request; everything else is what it refers to.

Tested 2026-12-25 on one unit: PlayStation Portal, system software 7.3.0,
rooted for that boot with the public qLiteOut 7.3.0 chain, Vulcan as the home
app. PS5Upload 14.0.4 Android APK. PS5 Pro (jailbroken) and PS5 Slim on the
same LAN.

| file | what |
|---|---|
| `ISSUE.md` | the request as filed |
| `screens/00-launcher-with-apps.png` | the Portal's home screen with PS5Upload installed |
| `screens/01-apk-first-launch.png` | first launch: "No PS5 here yet" and the file-access banner |
| `screens/02-apk-after-file-access-granted.png` | after file access was granted from a shell: "Add a PS5" appears |
| `screens/03-apk-add-a-ps5.png` | the "Add a PS5" dialog (scan, invite, address) |
| `screens/04-apk-play-tab-error.png` | the Play screen in the APK with the decoder error (PSN name covered) |
| `screens/06-hosted-play-page-in-cromite.png` | the hosted Play page loaded on the Portal in a Chromium build that has H.264 |
| `screens/07-codec-probe-in-cromite.png` | the codec probe's output on the Portal |
| `screens/08-photo-portal-running-the-probe.jpg` | the same screen, photographed on the unit |
| `codec-probe.html` | the probe page (WebCodecs `VideoDecoder.isConfigSupported`, `<video>.canPlayType`, Gamepad API) |
| `logs/01-device.txt` | build, chip, screen, input devices, WebView, MediaCodec decoders, missing packages, the app as installed |
| `logs/02-stock-webview.txt` | the stock WebView package and what Android says about providers |
| `logs/03-codec-probe-cromite.txt` | the probe's full output in Cromite 153 on the Portal |
| `logs/04-app-play-screen-text.txt` | the Play screen's text, read from the app's accessibility tree |
| `logs/05-engine-log.txt` | the engine's own log lines while the app was open |
| `logs/06-how-the-app-was-installed.txt` | `adb install` fails on this unit; what works; the file-access grant |

Not included on purpose: network names and addresses of the LAN other than
the console's private address where the engine's log shows it, account names,
and anything from Sony's own app.
