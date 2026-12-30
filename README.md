# Masphor Recorder

**Record and stream on Windows.** Keep your mic, game and other apps together in playback, with a separate track for each source when you edit.

## Download

**[Download Masphor Recorder 1.0.8 for Windows x64](https://github.com/mmaspoc/Masphor-Recorder-Downloads/releases/download/v1.0.8/Masphor-Recorder-1.0.8-Windows-Installer.exe)**

[Release notes, notices and checksums](https://github.com/mmaspoc/Masphor-Recorder-Downloads/releases/tag/v1.0.8) · [All releases](https://github.com/mmaspoc/Masphor-Recorder-Downloads/releases)

## What's new in 1.0.8

**Display recording** now asks for confirmation and shows the selected audio inputs. You can switch sources after cancelling or stopping.

**Capture and Replay** now request borderless recording when Windows already allows it. The recording indicator stays visible. Windows may require the outline if access is restricted or another app requests a border.

**Replay** keeps recent frames and window audio in memory. Save a 10, 20 or 30 second clip without ending the session.

## Updating

- **On 1.0.6 or 1.0.7** finish recording and select **Settings → General → Update & Restart**.
- **On 1.0.5 or earlier** close Recorder and run the installer once. Those versions check an older update address.

The standalone installer is unsigned. Windows may display an unknown publisher warning. Compare its SHA-256 checksum before running it.

`6ca0a7df1d31dd0ed3aa0c51bc43d7d1fcae5a9e8d14437cb3019866e96abe9d`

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

[Report a bug](https://github.com/mmaspoc/Masphor-Recorder-Downloads/issues) · [maspoc on GitHub](https://github.com/mmaspoc) · [Official website](https://maspoc.netlify.app/)

This repository hosts public Windows downloads and the signed update feed. Recorder’s editable project stays private. The matching source archives cover the separately licensed media tools.
