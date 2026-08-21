# Speech to Text

Speech to Text is the normal dictation workflow. Voice2Win records while its global shortcut is active, transcribes the audio locally, optionally improves the result with local AI, and inserts the final text into the application that was active when recording started.

## Recording modes

The mode is shared by Speech to Text and Voice Command shortcuts.

| Mode | How it works |
| --- | --- |
| Hold | Hold the shortcut while speaking. Releasing it ends the recording and starts transcription. |
| Latch | Press and release once to start, speak, then press and release again to stop. |
| Hybrid double-tap | Hold normally, or press the shortcut twice briefly to enter latch mode. Press once more to stop a latched recording. |

The mode is selected under **Settings → Key Combination**.

## Normal workflow

1. Switch to the target application and place the cursor.
2. Start recording with the configured shortcut.
3. Speak naturally. The on-screen recording indicator confirms that Voice2Win is listening.
4. End the recording. Depending on your settings, preliminary text may already be visible.
5. Voice2Win transcribes, formats, optionally enhances, and inserts the result.

Press `Escape` when a transcription or AI operation is taking unusually long and the cancellation hint is visible.

## Language selection and specialist terms

Select the language you mainly speak and in which the text should be written. This remains the right choice even if the dictation contains common foreign words. Automatic detection can be useful for frequently changing languages, but a fixed language is usually more reliable.

Use **Custom specialist terms and names** in **Settings → Audio Transcription** to add names, abbreviations, product terms, or unusual spellings. These entries guide Whisper recognition; they are not automatic text replacements.

## Dictation formatting

The Audio Transcription settings can apply the following formatting before insertion:

- **Convert spoken punctuation** converts words such as “period,” “comma,” and “new line” into punctuation. German and English commands are recognized at the same time.
- **Remove period at end of text** is useful for search boxes and short form fields.
- **Lowercase first letter** helps continue a sentence at the cursor.
- **Connect consecutive dictations** adjusts leading spaces and capitalization based on the previous insertion in the same application.

## Transcription history

Voice2Win stores a daily history on the device. You can:

- Browse another day and search that day's entries.
- Copy an entry or show the complete merged text.
- Play the recording when the corresponding Waveform Audio File Format (WAV) file was saved.
- Retranscribe with the current model and either replace the entry or create a new one.
- Delete individual entries.

Nearby recordings can be displayed as a merged group. Saving WAV recordings enables playback and retranscription but uses more disk space. Deleting the WAV files keeps the text while permanently removing playback and retranscription for those recordings.

## Text insertion modes

Voice2Win supports three insertion methods:

- **Clipboard** — fast and reliable for long text and special characters. Voice2Win temporarily replaces the clipboard and normally restores its previous contents.
- **Unicode** — independent of the keyboard layout and the default on macOS and Linux, but some Windows applications do not process simulated Unicode reliably.
- **Scan Code** — resembles physical keyboard input and can help difficult Windows applications, but it depends on the active keyboard layout.

If characters are missing, increase **Keyboard simulation delay**. Remote desktop applications may need scan codes, Unicode, or an alternative clipboard paste shortcut. See [Troubleshooting](https://github.com/Appshines/Voice2Win/wiki/Troubleshooting).

## Recording indicator and sound feedback

The recording indicator stays visible above other applications and can use different visualization styles, colors, positions, and sizes. Start and stop sounds can be enabled separately for Speech to Text and Voice Command, with individual sound, duration, and volume settings. Custom synthetic sound presets are also supported.

For text that should appear while you speak, continue with [Real-Time Transcription](https://github.com/Appshines/Voice2Win/wiki/Real%E2%80%90Time-Transcription).
