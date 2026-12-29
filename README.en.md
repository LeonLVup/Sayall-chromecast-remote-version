# 🎙️ Dictate on your Mac with a Chromecast remote

[简体中文](README.md)

Hold the remote’s microphone button to speak, then release it to get text from Doubao Input Method or WeType (WeChat Input Method). You can also map 12 buttons, including the direction and volume buttons, to Mac shortcuts.

[**⬇️ Download the Mac app (2.0.23 / 581 preview)**](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/download/v2.0.23-chromecast.581/Chromecast-Remote-macOS-2.0.23-581-arm64.zip) · [Release notes](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/tag/v2.0.23-chromecast.581)

## ✨ What’s new in 2.0.23 (581)

- **Rebased onto upstream SayAll `v2.0.23` (`9907ff85`)**: Brings in upstream 2.0.10–2.0.23 stability fixes (bounded audio graph setup, removal of the blocking voice-tool panel observer, profile & HID source routing hardening) and new features (Common Phrases, Button Profiles, Remote Mouse Mode with cursor halo, and more).
- **Fixed mid-speech virtual audio teardown**: Active/pending/draining Chromecast voice sessions and connected Chromecast state are now protected from the 600s `idle_timeout` audio engine shutdown, while still releasing audio after 10 minutes of idle so Mac sleep works normally.
- **Fixed post-wake voice reconnection & timeout blacklisting**: Transient BLE errors (`initialization_timeout`, `subscription_failed`, `transport_error`) now run bounded prompt retries (1.5s × 3, then normal polling) instead of permanently blacklisting the remote UUID. System and display wake proactively recover the G9N9N voice link, virtual audio engine, and HID native key suppression.
- **Preserved “Switch Between Doubao and WeType”**: Toggle cleanly between Doubao Input Method and WeType with a single button, even after temporarily switching to ABC.

## 💻 Compatibility and installation

You’ll need an **Apple silicon Mac (macOS 14 or later)** and a **Chromecast with Google TV Voice Remote (G9N9N, VID/PID `18D1:9450`)**. Check the model inside the battery compartment. The Google TV Streamer remote and other models remain untested.

Unzip the download, move **Chromecast Remote for Mac.app** to Applications, and open it. Build 581 is ad hoc signed and has no Apple notarization. If macOS can’t verify the developer, confirm where you downloaded the app and see [Apple’s instructions](https://support.apple.com/en-us/102445).

## ⚙️ First-time setup

1. **Pair the remote.** Use **System Settings → Bluetooth**. If the remote doesn’t appear, hold Back and Home together until the light flashes. Select the remote in the app’s connection settings, grant Bluetooth, Input Monitoring, and Accessibility permissions when prompted, then quit and reopen the app.
2. **Set up a virtual microphone.** Use **MiRemoteV 2ch** or **SayAll** if already installed, or follow the [SayAll setup guide](https://github.com/HD838A/remote-mic-app/blob/9907ff8551ecac2980f93f0799e99dc37de89638/README.en.md). Select the same device for the app’s audio output and your input method’s microphone.
3. **Try dictation.** Set hold-to-talk to **Fn** and turn off global voice shortcuts in Doubao and WeType. If you use Doubao’s hands-free mode, give it a different shortcut. Switch to the input method you want, click in a note, hold the remote’s microphone button while you speak, then release it.

To switch input methods with Netflix, open **Buttons → Netflix → Single Click → System & Media** and select **Switch Between Doubao and WeType**.

[Google pairing guide](https://support.google.com/chromecast/answer/10109990) · [Report an issue](https://github.com/LeonLVup/Sayall-chromecast-remote-version/issues)

## 🛠️ Build from the patch

Requires an Apple silicon Mac on macOS 14+ and Swift 6.2+ (Xcode or Command Line Tools):

```bash
git clone https://github.com/LeonLVup/Sayall-chromecast-remote-version.git
git clone https://github.com/HD838A/remote-mic-app.git
cd remote-mic-app
git switch --detach 9907ff8551ecac2980f93f0799e99dc37de89638
git apply ../Sayall-chromecast-remote-version/sayall-chromecast-source.patch

SAYALL_PRIVATE_PLATFORM_MODE=public SAYALL_PUBLIC_CHROMECAST_VOICE=1 \
  xcrun swift build --disable-keychain --product RemoteMic
```

## 📦 Source and license

This is a third-party adaptation of [SayAll by HD838A](https://github.com/HD838A/remote-mic-app) (`v2.0.23` / `9907ff85`). The voice implementation builds on [upstream PR #876](https://github.com/HD838A/remote-mic-app/pull/876). The [581 source archive](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/download/v2.0.23-chromecast.581/Chromecast-Remote-macOS-2.0.23-581-source.tar.gz) includes full packaging steps in `CHROMECAST-BUILD.md`.

[GPL-3.0-only](LICENSE.md) · [Copyright](COPYRIGHT.en.md) · [Upstream icon license](LOGO-LICENSE.en.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Developer docs](DOCUMENTATION.md)
