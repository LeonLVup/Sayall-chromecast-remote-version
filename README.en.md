# SayAll · Chromecast Remote Edition

[简体中文](README.md) · [Download 2.0.23 (581)](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/download/v2.0.23-chromecast.581/Chromecast-Remote-macOS-2.0.23-581-arm64.zip) · [Release notes](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/tag/v2.0.23-chromecast.581)

Turn a spare Chromecast voice remote into a wireless mic for your Mac. Hold the mic button to dictate into Doubao or WeType, and map the other 12 buttons (D-pad, volume, Netflix, etc.) to your everyday Mac shortcuts.

| Item | Details |
| --- | --- |
| Mac | Apple silicon Mac running macOS 14 or later |
| Remote | Chromecast with Google TV Voice Remote, model **G9N9N** (printed inside the battery cover, VID/PID `18D1:9450`) |
| Upstream base | [HD838A / remote-mic-app](https://github.com/HD838A/remote-mic-app) `v2.0.23` (`9907ff85`) |
| Signing | Ad-hoc signed, not notarized by Apple |

> [!NOTE]
> The Google TV Streamer remote and other models haven't been tested yet.

## What changed in 2.0.23 (581)

- Rebased onto upstream SayAll `v2.0.23`, bringing in Common Phrases, Button Profiles, Remote Mouse Mode, and recent stability fixes.
- Fixed audio cutting out mid-sentence when the 10-minute virtual audio idle timer kicked in during an active Chromecast session. Audio still releases normally after 10 minutes of idle so Mac sleep works as expected.
- Fixed the remote ignoring the first press (or getting stuck disconnected) after sleep or screen wake. Temporary BLE timeouts now retry instead of permanently blocking the remote, and waking your Mac proactively brings back the voice link, virtual mic, and button mappings.
- Kept the "Switch Between Doubao and WeType" action for the Netflix button. Switching to ABC in between won't break the toggle.

## Quick setup

1. **Install the app**
   Download [Chromecast-Remote-macOS-2.0.23-581-arm64.zip](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/download/v2.0.23-chromecast.581/Chromecast-Remote-macOS-2.0.23-581-arm64.zip), unzip it, and drag **Chromecast Remote for Mac.app** into Applications. Because it's ad-hoc signed, macOS may block the first launch; allow it in **System Settings → Privacy & Security** ([Apple's guide](https://support.apple.com/en-us/102445)).

2. **Pair the remote and grant permissions**
   Pair the remote in **System Settings → Bluetooth** (if it doesn't show up, hold Back + Home until the light flashes). Select it inside the app's Connection view, grant Bluetooth, Input Monitoring, and Accessibility permissions, then quit and reopen the app.

3. **Pick a virtual microphone**
   If you already have **MiRemoteV 2ch** or **SayAll**, select it right away; otherwise install the driver following the [upstream guide](https://github.com/HD838A/remote-mic-app/blob/9907ff8551ecac2980f93f0799e99dc37de89638/README.en.md). Just make sure the app's audio output and your input method's microphone point to the same device.

4. **Test dictation**
   Set hold-to-talk to **Fn** in Doubao or WeType and turn off their global voice shortcuts (if you use Doubao hands-free mode, pick a different key). Click into Notes, hold the mic button to speak, and release.

Want the Netflix button to bounce between Doubao and WeType? Go to **Buttons → Netflix → Single Click → System & Media** and choose **Switch Between Doubao and WeType**.

Helpful links: [Google pairing guide](https://support.google.com/chromecast/answer/10109990) · [Issues](https://github.com/LeonLVup/Sayall-chromecast-remote-version/issues)

<details>
<summary>Build from the patch yourself</summary>

Requires an Apple silicon Mac (macOS 14+) and Swift 6.2+ (Xcode or Command Line Tools):

```bash
git clone https://github.com/LeonLVup/Sayall-chromecast-remote-version.git
git clone https://github.com/HD838A/remote-mic-app.git
cd remote-mic-app
git switch --detach 9907ff8551ecac2980f93f0799e99dc37de89638
git apply ../Sayall-chromecast-remote-version/sayall-chromecast-source.patch

SAYALL_PRIVATE_PLATFORM_MODE=public SAYALL_PUBLIC_CHROMECAST_VOICE=1 \
  xcrun swift build --disable-keychain --product RemoteMic
```

The [581 source archive](https://github.com/LeonLVup/Sayall-chromecast-remote-version/releases/download/v2.0.23-chromecast.581/Chromecast-Remote-macOS-2.0.23-581-source.tar.gz) also includes full packaging steps in `CHROMECAST-BUILD.md`.

</details>

## Credits and license

Built on [SayAll by HD838A](https://github.com/HD838A/remote-mic-app) (`v2.0.23` / `9907ff85`), with public Chromecast voice support adapted from [upstream PR #876](https://github.com/HD838A/remote-mic-app/pull/876).

[GPL-3.0-only](LICENSE.md) · [Copyright](COPYRIGHT.en.md) · [Upstream icon license](LOGO-LICENSE.en.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)
