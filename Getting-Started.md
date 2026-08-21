# Getting Started

## Installation

### Windows

Install Voice2Win from the [Microsoft Store](https://apps.microsoft.com/). The Store version receives updates through the normal Microsoft Store update mechanism.

### macOS

Download the latest Apple Silicon disk image from [GitHub Releases](https://github.com/Appshines/Voice2Win/releases). The filename follows the pattern `Voice2Win_macOS_x.y.z_arm64.dmg`.

### Linux

Download the package that matches your distribution from [GitHub Releases](https://github.com/Appshines/Voice2Win/releases):

| Package | Use it for |
| --- | --- |
| AppImage | Most distributions; no installation required |
| `.deb` | Debian, Ubuntu, and Linux Mint |
| `.rpm` | Fedora and openSUSE |
| `.tar.gz` | Generic archive for other distributions |

For the AppImage, make the file executable before starting it:

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

Linux works best in an X11 desktop session. In a pure Wayland session, global keyboard shortcuts and automatic text insertion may not be available. PulseAudio or PipeWire with `pipewire-pulse` is required for microphone input.

## First-run setup wizard

The setup wizard prepares the application in a few guided steps:

1. **Select Microphone** — speak normally and watch the level meters. Voice2Win proposes the microphone with the strongest detected signal, but you can choose another device.
2. **Select Transcription Language** — choose the language you mainly speak and want as output. Common foreign words are usually handled automatically. Automatic language detection is available, but a fixed language normally gives more predictable results.
3. **Choose when text appears** — select real-time transcription for earlier preliminary text, or transcription after recording for the most straightforward and accurate workflow.
4. **Select audio feedback** — decide whether other audio should be muted while a shortcut is held and whether start and stop signals should play.
5. **Review hardware** — the wizard shows the main processor, memory, graphics cards, and graphics memory it detected.
6. **Automatic model selection** — Voice2Win chooses suitable models for the hardware and selected options, downloads them, and activates them.

Models can be large. Keep the application open until every preparation step reports that it is complete. Model downloads require internet access; later speech recognition and local AI processing do not.

## Your first dictation

1. Open the target application and place the text cursor where the dictation should appear.
2. Hold the configured Speech to Text keyboard shortcut.
3. Speak clearly at a normal volume.
4. Release the shortcut. Voice2Win transcribes the recording and inserts the result at the saved cursor position.

If you selected latch mode, briefly press and release the shortcut to start recording, then press it again to stop. See [Speech to Text](https://github.com/Appshines/Voice2Win/wiki/Speech-to-Text) for all recording modes.

## Main window at a glance

- **Recording Device** selects a local microphone, a connected mobile device, or a connected companion client.
- **Current Model** selects the downloaded model for the active transcription engine.
- **Transcription Language** controls the main spoken and output language.
- The tabs open Speech to Text, Conversation Recording, Voice Command, AI Enhancement, and Connect Mobile Device.
- The magic-wand button starts the setup wizard again.
- The gear button opens Settings.

## Recommended initial choices

- Keep the default automatic model selection unless you already know the memory and speed tradeoffs.
- Choose a fixed transcription language.
- Start with the default hold-to-record shortcut mode.
- Keep audio normalization and start-noise cleanup enabled.
- Keep clipboard insertion on Windows unless a target application has a specific problem with it.

Next: [Speech to Text](https://github.com/Appshines/Voice2Win/wiki/Speech-to-Text).
