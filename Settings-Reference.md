# Settings Reference

Open Settings with the gear button. **OK** validates and saves changes; **Cancel** discards changes made in the dialog. Some changes reload models or restart network services in the background.

## Audio Transcription

### Language and insertion

- **Transcription Language** — main spoken and output language. A fixed choice is normally more reliable than Automatic.
- **Keyboard simulation delay** — 0–50 milliseconds between simulated key events; increase it when a target application loses or reorders characters.
- **Keyboard simulation** — Clipboard, Unicode, or Scan Code. Clipboard is the Windows default; Unicode is the macOS and Linux default.
- **Wait time before insertion** — clipboard stabilization delay, 0–2000 milliseconds; default 40.
- **Paste key combination** — selects the paste shortcut. Alternatives can help remote desktop or terminal applications.
- **Collect AI output and insert it in a single step** — prevents partial insertion while AI text is still arriving; disabled by default.
- **Restore previous clipboard** — restores the clipboard after paste; enabled by default.
- **Wait time before restoring** — default 120 milliseconds.
- **Use clipboard for problematic target applications** — automatically prefers the robust clipboard path for known difficult targets; enabled by default.

### Dictation formatting

- Convert spoken punctuation.
- Remove one trailing period.
- Lowercase the first letter.
- Connect consecutive dictations in the same application.

### Recording

- **Speech detection sensitivity** — 0–100 percent; lower values detect quieter speech. Default 35 percent.
- **Clean up recording start** — ignores the first 0–500 milliseconds to remove key and handling noise. Default 250 milliseconds.
- **Normalize audio recording automatically** — enabled by default, target level 85 percent.
- **Save recordings as Waveform Audio File Format (WAV) files** — enabled by default; required for playback and retranscription.
- **Delete Existing WAV Files** — deletes saved audio but preserves transcription text.
- **Custom specialist terms and names** — guides Whisper toward unusual spellings, names, and domain terms.

## Key Combination

- Select Hold, Latch, or Hybrid double-tap recording behavior.
- Mute global audio output while a shortcut is pressed; enabled by default.
- Define separate Speech to Text and Voice Command shortcuts.
- Enable start and stop signals independently for each shortcut.
- Choose a built-in or custom signal and adjust duration and volume.
- Duplicate global shortcuts are rejected so two actions cannot compete.

## General

### Display

- **Language** changes the user-interface language.
- **Use Dark Theme** switches between light and dark appearance.
- **Recording Indicator style** — Simple Level, Wave, Wave Bars, Wave Level, or Spectrum.
- **Color Scheme** — Coral, Ocean, Violet, Emerald, Sunset, Sky, Rose, Mint, Amber, or Slate.
- **Position & Size** — top, center, or bottom combined with small, medium, or large.

### Application behavior

- **Automatic start** — platform-specific. Windows offers disabled, a delayed Explorer/registry start, Task Scheduler, or the packaged-app login setting. Linux uses the freedesktop.org XDG autostart standard; macOS uses a login item.
- **Always start with elevated rights** — Windows Task Scheduler option for inserting text into applications that also run elevated.
- **Show notice dialog to allow text input on automatic start** — helps with Windows security behavior.
- **Show splash screen during model loading** — shows startup progress when auto-starting.
- **Play sound when the model has loaded** — enabled by default; choose sound, duration, and volume.
- **Minimize program when closing** — enabled by default.
- **Check for updates automatically** — enabled by default.

On Linux, the **Global keyboard shortcuts & text insertion** status reports whether the current X11 or Wayland session supports input automation.

### Storage locations

- **Save transcriptions in** — daily text and optional WAV history.
- **Delete old transcriptions / Maximum age in days** — automatically removes history older than the configured age; disabled by default.
- **Save models in** — main transcription and stream-model storage.
- **Create or move all application data under my user folder** — relocates settings, logs, models, and history under a selected user-owned root. The move occurs during restart.

## Real-Time Transcription

- Enable or disable preliminary text while recording.
- Choose Block Transcription or Stream Transcription.
- Limit text display height to 10–90 percent of screen height; default 50 percent.
- Configure block window, hop, overlap, stability, silence, and sentence-repair values.
- Configure stream runtime, Fast or Accurate model, sentence refinement window, and cached stream models.

See [Real-Time Transcription](https://github.com/Appshines/Voice2Win/wiki/Real%E2%80%90Time-Transcription) for detailed effects and defaults.

## AI Models

- Select Whisper or Parakeet and a downloaded model.
- Manage downloads for each transcription engine.
- Assign Audio Transcription and AI Enhancement to the main processor, a graphics card, an AI server, or another Voice2Win computer.
- Add Ollama and LM Studio profiles and discover servers on the local IPv4 network.
- Share the local runtime with other Voice2Win instances using a port and optional password.
- Configure AI context size, maximum tokens, temperature, minimum transcription length, system prompt, and alternative model storage.

See [AI Models and Hardware](https://github.com/Appshines/Voice2Win/wiki/AI-Models-and-Hardware) and [AI Enhancement](https://github.com/Appshines/Voice2Win/wiki/AI-Enhancement).

## Conversation Recording

- Choose and manage the speaker-recognition model.
- Set speaker separation sensitivity from Low to Very high.
- Set speech detection sensitivity from 0–100 percent.

## Client Connections

This tab is visible only in developer mode. It controls the separate same-network server used by the Windows companion client:

- Allow client connections.
- Choose port and network adapter.
- Copy the token-protected connection address.
- Review connected clients and whether each offers a microphone, keyboard shortcuts, or both.

See [Companion Client](https://github.com/Appshines/Voice2Win/wiki/Companion-Client).
