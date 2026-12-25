## The request

Please make the PlayStation Portal a way to play a jailbroken PS5 through PS5Upload.

The Portal is the natural handheld for this: an 8-inch 1080p 60 Hz screen, DualSense-class controls, and Qualcomm H.264/H.265 hardware decoders. It also cannot play a jailbroken console today. Its own Remote Play needs the console signed in to PSN, which many jailbroken consoles are not, so for anyone who owns both the Portal just sits in a drawer.

I'm not asking for a particular implementation, and it does not have to be the Android APK on a jailbroken unit. That is simply the only way I could put software on the Portal, so it is the route I tested. If you would rather support the Portal some other way, that is just as good. What I would like is for "play my jailbroken PS5 on the Portal" to work in some form.

## What I tested

- PlayStation Portal, system software 7.3.0, rooted for that boot with the public qLiteOut 7.3.0 chain, Vulcan as the home app.
- PS5Upload 14.0.4 Android APK (`PS5Upload-14.0.4-android.apk`, arm64, versionCode 14000004).
- A jailbroken PS5 Pro and a PS5 Slim on the same LAN.

### Works

- Installs and starts (see "Installing" below for one quirk), full-screen in landscape, touch input fine.
- The engine runs and answers at `http://127.0.0.1:19113` (TCP 19113, UDP 19261).
- Finds consoles on the LAN and pairs: both consoles appear under "Your PS5s" (`PS5 Pro 30th`, `PS5 Slim — Connected · FW 13.60`), and I paired the Pro.
- The Home screen and the "Add a PS5" flow render and respond.

| first launch | after file access was granted | Add a PS5 |
|---|---|---|
| ![first launch](https://raw.githubusercontent.com/appleforever11/ps5upload-portal-report/main/screens/01-apk-first-launch.png) | ![file access](https://raw.githubusercontent.com/appleforever11/ps5upload-portal-report/main/screens/02-apk-after-file-access-granted.png) | ![add a PS5](https://raw.githubusercontent.com/appleforever11/ps5upload-portal-report/main/screens/03-apk-add-a-ps5.png) |

### Does not work: Play

The Play screen shows the console and the Start button, and above them this:

> **This device has no H.264 video decoder, so Remote Play cannot show the picture.**
> Use a current Chrome, Edge or Safari, or the desktop app on Windows or macOS.

![Play screen error](https://raw.githubusercontent.com/appleforever11/ps5upload-portal-report/main/screens/04-apk-play-tab-error.png)

*(Screenshot of the Play screen in the APK; the PSN name is covered. The same text, read from the app's accessibility tree, is in `logs/04-app-play-screen-text.txt`.)*

**Cause.** The Portal's screens run in Sony's stock WebView, `com.android.webview` 109.0.5414.123, and it has no H.264. Nothing can be done about that from outside. It is the only WebView provider on the unit; as far as I can tell Android will not accept another one (the provider has to be listed in the system config, signed to match, and be a system package). There is no Google WebView, no Chrome and no other browser on it. I could not find a custom ROM or a bootloader unlock for the Portal either.

So this is probably why it has not come up: on a phone, Google's WebView has H.264.

**The hardware is not the problem.** The unit exposes hardware decoders for exactly these formats:

```
c2.qti.avc.decoder
c2.qti.avc.decoder.low_latency
c2.qti.hevc.decoder
c2.qti.hevc.decoder.low_latency
```

To check that a different engine really can use them, I ran the probe page from this folder (`codec-probe.html`) on the same unit in a Chromium build that includes H.264 (Cromite 153):

| probe | result |
|---|---|
| WebCodecs `VideoDecoder`, H.264 High, 1920x1080 @ 60 | **supported** |
| same with `hardwareAcceleration: "prefer-hardware"` | **supported** |
| `<video>` H.264 / H.265 | probably / probably |
| WebCodecs VP9 / AV1 | supported / supported |
| WebCodecs H.265 | not supported |

![codec probe on the Portal](https://raw.githubusercontent.com/appleforever11/ps5upload-portal-report/main/screens/07-codec-probe-in-cromite.png)

So the moment the picture is decoded by anything other than the stock WebView, the Portal can show it.

## What I think would fix it (from the outside; you know the code)

1. **Decode with the platform decoder in the Android build.** The engine already has the H.264 frames. Handing them to MediaCodec (`c2.qti.avc.decoder.low_latency`) and a Surface would bypass the WebView's codec set entirely, and may well be lower-latency than WebCodecs on other Android devices too.
2. **Or detect a WebView without H.264 and fall back**, for example to a browser engine that has it. On the Portal that means a sideloaded Chromium with codecs. I could load the hosted Play page there ([screenshot](https://raw.githubusercontent.com/appleforever11/ps5upload-portal-report/main/screens/06-hosted-play-page-in-cromite.png)); it asks for a code and I did not get as far as a stream, so I cannot promise that route works.
3. **Two smaller things that make the app behave on this device**, described below: the file-access prompt has no Settings page that can answer it, and `adb install` does not work on the unit.

I have the unit here and I'm glad to test builds, re-run the probe, or capture whatever logs would help.

<details>
<summary><strong>Device facts</strong> (full file: <code>logs/01-device.txt</code>)</summary>
<br>

- Android 13 (SDK 33), security patch 2023-02-05, `ro.build.type` user. `ro.build.fingerprint` = `playstation/bengal_515/bengal_515:13/7.3.0-20261002.r1-rel/0:user/enc:signed:release-keys`
- SoC Qualcomm SG4150P (`bengal`), Adreno 610, 3.8 GB RAM, about 5 GB free on `/data`
- Screen 1080x1920, density 280; apps run in landscape at 1920x1080
- Not installed: `com.android.settings`, `com.google.android.gms`, `com.android.vending`, `com.google.android.webview`, `com.android.chrome`
- Stock WebView: `com.android.webview` 109.0.5414.123 (minSdk 24, targetSdk 33) in `/product/app/webview`, the only WebView provider (`logs/02-stock-webview.txt`)
- Controller: a standard HID gamepad on an internal USB port (USB `054C:0CE6`, "Sony Interactive Entertainment Wireless Controller"), with a motion-sensor node beside it. It reports `BTN_NORTH`, `BTN_EAST` and `BTN_WEST` (there is no `BTN_SOUTH` in its capability list), both shoulder buttons and triggers, Select, Start, the PS button as `BTN_MODE`, both stick buttons, `ABS_X/Y/Z/RX/RY/RZ` (0..255) and the D-pad as `ABS_HAT0X/Y` (`logs/01-device.txt`). One thing to know: the controller board is powered with the screen. The stock screen timeout is 15 seconds, and while the Portal sleeps the board is gone from the USB bus, so "no gamepad" only means the unit had slept; it is back within seconds of waking.

</details>

<details>
<summary><strong>Installing on the Portal</strong> (full file: <code>logs/06-how-the-app-was-installed.txt</code>)</summary>
<br>

`adb install` fails on this unit with `adb: failed to install: cmd: Can't find service: package`. Pushing the APK and installing from a shell with the shell SELinux context works:

```
adb push PS5Upload-14.0.4-android.apk /data/local/tmp/
adb shell
echo -n u:r:shell:s0 > /proc/self/attr/current; pm install -r -g /data/local/tmp/PS5Upload-14.0.4-android.apk
```

The app then shows in the launcher and survives reboots like any app.

On first launch the app shows "Allow file access for Android uploads". The Portal has no Settings app, so there is no page to grant it from. After Retry the banner says so itself: *"This device has no settings page for file access. Uploading from it may not work; everything else does."* Granting it from a shell cleared the banner:

```
echo -n u:r:shell:s0 > /proc/self/attr/current; appops set com.phantomptr.ps5upload MANAGE_EXTERNAL_STORAGE allow
```

It would help if the app recognised this case and showed that command, or offered another way in.

</details>

<details>
<summary><strong>Codec probe</strong> (page: <code>codec-probe.html</code>, output: <code>logs/03-codec-probe-cromite.txt</code>)</summary>
<br>

Open `codec-probe.html` in any Chromium from a secure context (for example `http://localhost`). It calls `VideoDecoder.isConfigSupported()` for H.264, H.265, VP9 and AV1 at 1920x1080 @ 60, asks `<video>.canPlayType()` for H.264 and H.265, and lists gamepads. Output on the Portal in Cromite 153:

```
browser: Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/153.0.0.0 Safari/537.36
secure context: true
WebCodecs: true
H.264 High 1080p60 (avc1.640033): SUPPORTED [no-preference]
H.264 High 1080p60 hardware: SUPPORTED [prefer-hardware]
H.264 Baseline (avc1.42001f): SUPPORTED [no-preference]
H.265 1080p60 (hvc1.1.6.L153.B0): not supported [no-preference]
VP9 (vp09.00.51.08): SUPPORTED [no-preference]
AV1 (av01.0.13M.08): SUPPORTED [no-preference]
<video> H.264: probably
<video> H.265: probably
gamepads visible: 0
audio output: true
```

The gamepad count is 0 because Chrome does not list a gamepad until a button is pressed on it, and the Portal had been asleep.

The same page was not run in the stock WebView: it exposes no debugging socket, and no other app on the unit loads pages into it. For the stock WebView the evidence is the app's own message above.

![the Portal running the probe](https://raw.githubusercontent.com/appleforever11/ps5upload-portal-report/main/screens/08-photo-portal-running-the-probe.jpg)

</details>

<details>
<summary><strong>The Play screen and the engine's log</strong> (<code>logs/04-app-play-screen-text.txt</code>, <code>logs/05-engine-log.txt</code>)</summary>
<br>

Play screen, from the accessibility tree (PSN name left out):

```
Play — Stream a PS5 into this app and play it
Start   |  Picture   |  Frame rate   |  Settings   |  Share your screen
Streams as: <PSN name>   Stream as another user…
This device has no H.264 video decoder, so Remote Play cannot show the picture.
Use a current Chrome, Edge or Safari, or the desktop app on Windows or macOS.
Press Start to play this PS5 here.
ps5upload-engine — the app's backend (http://127.0.0.1:19113)
Show activity: Nothing running   Other devices: 1   Capture
```

The engine's log (logcat tags `PS5Upload`, `RustStdoutStderr`) shows it serving the UI and polling normally; the lines about the console were:

```
[engine:info] [tailnet] ava1 192.168.50.200: no session through the home network at 192.168.50.200:9120 in 26 ms: network: Connection refused (os error 111)
[engine:info] loader port: connecting to 192.168.50.200:9021 (is a loader up? (the helper's port is closed))
```

Nothing in the log mentions the codec check, which fits the check running in the WebView.

</details>

## Everything else

All screenshots and logs are in [this repository](https://github.com/appleforever11/ps5upload-portal-report). Thanks for reading, and for the app.
