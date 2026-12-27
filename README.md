# Masphor Recorder

**Record and stream on Windows.** Keep your mic, game and other apps together in playback, with a separate track for each source when you edit.

## Download

**[Download Masphor Recorder 1.0.7 for Windows x64](https://github.com/mmaspoc/Masphor-Recorder-Downloads/releases/download/v1.0.7/Masphor-Recorder-1.0.7-Windows-Installer.exe)**

[Release notes, notices and checksums](https://github.com/mmaspoc/Masphor-Recorder-Downloads/releases/tag/v1.0.7) · [All releases](https://github.com/mmaspoc/Masphor-Recorder-Downloads/releases)

## What's new in 1.0.7

In Streaming, the yellow Windows outline now stays off when Windows permits borderless capture. This applies to previews, live streams and **Record on this PC** for games, windows and displays. Recorder checks again when it reopens the source. No setup is needed.

Recorder keeps its recording and live status visible. Windows may show the outline if it requires one or if another app requests one for the same source. Standard Capture and Replay keep their existing behavior.

## Updating

- **On 1.0.6** finish recording and select **Settings → General → Update & Restart**. Recorder checks for the signed update when you click the button.
- **On 1.0.5 or earlier** close Recorder and run the installer once. Those versions check a discontinued site.

The standalone installer is unsigned. Windows may display an unknown publisher warning. Compare its SHA-256 checksum before running it.

`6bab44c2e230a48abbb965fe1649166c03ccd169a4eba1636a45589a64202531`

## Audio in Capture

1. Enable the sounds you want in **Capture**. Choose up to three extra apps in **Settings → Audio**. If you use desktop audio, it may already include your game and the other apps.
2. Stop recording and wait for mixing to finish. With several inputs, **Full mix** is the first audio track. Play or share that one video. **Copy to MP4** preserves the mix and individual audio tracks.
3. For separate control in a multitrack editor, mute **Full mix** while using the individual tracks. The original mic stays in the file even when you reduce noise in the playback mix.

Keep free space for a temporary copy while saving. If the mix cannot be completed, the original recording remains. Older recordings stay unchanged.

## Streaming and local MP4 recording

- Select a game, window or display. For local-only recording, leave all streaming platforms unchecked. Wide and Vertical are independent and both start checked.
- Stream to YouTube, Twitch or TikTok together or individually. TikTok requires a compatible RTMPS server and stream key. Check the preview and confirm each destination before going live.
- Streaming saves selected source audio or silence. Use standard Capture for your microphone and multiple app tracks. Replay uses captured-app audio only.
- Display starts muted. System audio can include notifications. Use borderless mode if an exclusive fullscreen game blocks capture.

## Support

[Report a bug](https://github.com/mmaspoc/Masphor-Recorder-Downloads/issues) · [maspoc on GitHub](https://github.com/mmaspoc)

This repository hosts public Windows downloads and the signed update feed. Recorder’s editable project stays private. The matching source archives cover the separately licensed media tools.
