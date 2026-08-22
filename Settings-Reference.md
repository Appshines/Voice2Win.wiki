# Settings Reference

Open **Settings** with the gear button. **OK** saves the changes; **Cancel** discards them. Changes that affect models, runtimes, storage locations, or network services can take a moment to apply and may reload a component.

This reference is intended as a tuning guide, not only as a list of controls. The defaults are a good starting point for most local Windows installations. Change one related setting at a time, test it in the application where you actually dictate, and keep the previous value until the result is clearly better.

## Useful starting points

| Goal | Recommended starting point |
| --- | --- |
| Reliable everyday dictation in normal desktop applications | Fixed transcription language, **Clipboard** insertion, clipboard restoration enabled, default delays, audio normalization enabled |
| Dictation into a terminal or remote desktop | Try **Unicode** first if clipboard forwarding is unavailable. Otherwise keep **Clipboard** and select the paste shortcut accepted by the remote target. Use **Scan Code** for applications that only respond reliably to physical-key-like input. |
| Long documents | Fixed language, spoken punctuation, chained formatting, latch or hybrid hotkey mode, saved WAV recordings |
| Short search fields, chats, and commands | Remove trailing period; optionally use lowercase-first-letter formatting; hold hotkey mode avoids accidentally leaving recording active |
| Quiet or privacy-sensitive use | Disable saved WAV recordings, review transcription retention, disable clipboard insertion if clipboard-monitoring applications are a concern, and avoid remote runtimes |
| Lowest perceived latency | Disable real-time preview unless it is useful, use a fast local transcription model/runtime, keep insertion delays low, and do not collect AI output before insertion |

## Audio Transcription

### Language and specialist terms

- **Transcription language**: Select the language you speak most often. A fixed language normally starts faster and is more reliable than **Automatic**, especially for short dictations, names, and similar-sounding words. Use automatic detection only when you really switch languages between recordings; language detection has less evidence in a short phrase and can choose incorrectly.
- **Custom specialist terms and names**: Add uncommon names, product terms, abbreviations, and the spelling you want Whisper to prefer. Keep the list focused: it guides recognition but is not a guaranteed search-and-replace rule, and a large list of ordinary words can introduce unwanted bias. This guidance is intended for Whisper; another transcription engine may not use it in the same way.

### Text insertion method

The best insertion method depends on the target application. Test it in the most difficult program you use, not only in a simple editor.

- **Clipboard**: The best general choice on Windows and usually the fastest for long text, special characters, and complex Unicode. Voice2Win temporarily replaces the clipboard, sends a paste command, and can restore the previous contents. Clipboard managers or other applications can observe the temporary text, and clipboard forwarding may be disabled in a remote session.
- **Unicode**: Layout-independent and a good first alternative for remote sessions, non-Windows systems, and text containing characters that are not present on the current keyboard layout. Some games, terminals, legacy applications, and elevated windows do not accept simulated Unicode reliably.
- **Scan Code**: Behaves most like physical keyboard input and can help with older or unusual target applications. It depends on the active keyboard layout; a character that has no matching key on that layout may be missing or wrong. It is usually slower than a single clipboard paste for long text.
- **Keyboard simulation delay (0–50 ms)**: Leave it low unless Unicode or Scan Code insertion loses or reorders characters. Increase it in small steps for slow applications, virtual machines, or remote desktops. This setting only slows the simulated keystrokes; it does not improve speech recognition.
- **Use clipboard for problematic target applications**: Keep this enabled when using Unicode or Scan Code unless clipboard use is prohibited. Voice2Win can then fall back for known applications that do not accept simulated input well. Disable it only when clipboard privacy or clipboard forwarding is the reason you deliberately chose keyboard simulation.

### Clipboard insertion details

- **Wait time before insertion (0–2000 ms, default 40 ms)**: Time for the new clipboard value to become available before the paste shortcut is sent. Increase it when the target occasionally pastes the previous clipboard value or nothing at all, especially through remote clipboard synchronization. A larger value adds the same delay to every insertion.
- **Paste key combination**: Use **Ctrl+V** for normal Windows applications. Try **Ctrl+Shift+V** or **Shift+Insert** when a terminal, remote desktop, or AI tool treats Ctrl+V as something other than plain-text paste. Choose the shortcut expected by the final target, not necessarily by the local remote-desktop window.
- **Collect text during AI enhancement and insert it in a single step**: Enable this when progressive AI output moves the cursor, triggers formatting or autocomplete, or creates several undo steps. Disable it when seeing the result as early as possible is more important; collection waits until the AI result is complete before anything is inserted.
- **Restore previous clipboard**: Keep this enabled for normal work so Voice2Win does not destroy what you copied before dictation. Disable it only if you intentionally want the dictated result to remain on the clipboard or a specific target reads the clipboard after the paste shortcut has already returned.
- **Wait time before restoring (0–2000 ms, default 120 ms)**: Increase it when the target inserts nothing or only part of the text because the previous clipboard value is restored too quickly. Keep it only as high as required: during this interval the dictated text remains available to clipboard-aware applications.

### Dictation formatting

These options modify the recognized text before insertion. They are most useful when your dictations follow a consistent pattern.

- **Spoken punctuation**: Enable it for longer prose when you want phrases such as “comma”, “question mark”, or their language-specific equivalents converted into punctuation. Leave it off when those words may be literal content, or when you prefer the transcription model's automatic punctuation.
- **Remove trailing period**: Useful for search fields, chat messages, form fields, filenames, and voice commands where an automatically added final period is unwanted. Leave it off for complete sentences in documents and email.
- **Lowercase first letter**: Useful when dictation is normally inserted in the middle of an existing sentence. Leave it off for new sentences, headings, names, and standalone messages.
- **Connect consecutive dictations in the same application**: Enable it when you build one paragraph from several recordings; Voice2Win can maintain spacing and sentence context between them. Disable it when consecutive recordings usually go into different fields, or when you frequently move the caret manually between dictations.

### Speech detection and recording

- **Speech detection sensitivity (0–100, default 35%)**: Lower values accept quieter speech but can also treat breathing, clicks, or background noise as speech. Higher values filter noise more aggressively but may reject a soft voice or the ends of words. Start at the default and change it in small steps while watching the input level; moving the microphone closer is often better than using an extreme value.
- **Clean up recording start (0–500 ms, default 250 ms)**: Suppresses the hotkey click, handling noise, and leading silence at the beginning. Increase it if the first part of recordings contains a key click; reduce it if the first syllable is cut off or you dictate very short words immediately after pressing the hotkey.
- **Normalize recording (default on, target 85%)**: Recommended for ordinary microphones and changing speaking distance because it presents a more consistent level to the model. Disable it for an already normalized studio/virtual input, or when normalization noticeably raises constant background noise. The target is not a microphone gain control and cannot recover clipped audio.
- **Save WAV recordings (default on)**: Keep it enabled when you want playback, retranscription, quality comparison, or diagnostic evidence. Disable it when storage use or confidentiality matters more. Audio normally consumes much more space than text.
- **Delete saved WAV recordings**: Removes stored audio while keeping transcription text. Use it after checking that you no longer need playback or retranscription; deletion cannot recreate the original audio.

## Key Combination

### Recording mode

- **Hold**: Recording lasts only while the shortcut is held. Best for short, frequent dictations and the safest mode when accidental background recording must be avoided.
- **Latch**: Press once to start and again to stop. Best for long passages, accessibility use, or hands-free speaking, but it requires a deliberate stop action.
- **Hybrid / double tap**: Hold for a short recording or double-tap to latch. This is the most flexible default for mixed work. Use Hold instead if accidental double taps sometimes leave recording active.

### Shortcut and feedback choices

- Assign separate shortcuts for **Speech to Text** and **Voice Command**. Prefer combinations that are not already handled by the operating system, keyboard driver, remote desktop, or target application. Duplicate Voice2Win shortcuts are rejected.
- On Windows, Voice2Win usually cannot inject into an application running with higher privileges. Run Voice2Win elevated only when dictation into elevated applications is genuinely required; elevated global input access increases the impact of any application or configuration error.
- **Mute global audio output while the hotkey is pressed** is useful with speakers because system audio cannot feed back into the microphone. Disable it when using headphones or when hearing a meeting or media source during recording is necessary.
- Separate **start and stop signals** make latch/hybrid state clear when the indicator is not visible. Keep sounds short and quiet when using speakers so the microphone does not capture them. Increase duration or volume for accessibility, not to solve unreliable hotkey detection.

## General

### Display

- **Interface language** changes menus and labels only; it does not select the transcription language.
- **Dark theme** is a visual preference and does not affect recognition or performance.
- **Indicator style**: a simple level display is least distracting; waveform or bars make speech activity easier to judge; spectrum-style displays show more detail but are visually busier. Choose the style that helps you confirm microphone activity without covering the target application.
- **Color scheme, position, and size**: Use a high-contrast scheme and a position away from toolbars, captions, and the text caret. A larger indicator helps with accessibility and real-time text; a smaller one is better when only recording state matters.

### Application behavior

- **Autostart disabled** is best when Voice2Win is used occasionally. **Registry autostart** is the normal Windows choice for starting after sign-in. **Task Scheduler** is useful when startup order or elevated execution is required. On Linux, the app uses the per-user desktop autostart mechanism.
- **Run elevated with Task Scheduler** should remain off unless you must dictate into administrator applications. Elevation is not a performance option; it changes the security boundary of global keyboard access.
- **Show autostart confirmation dialog** is useful while validating a new automatic-start setup or on a shared computer. Disable it only when startup is trusted and should be unattended.
- **Show splash screen** helps when model/runtime initialization takes noticeable time. Disable it for a quieter tray-style startup.
- **Ready sound** confirms that startup and model preparation are complete, particularly when Voice2Win starts minimized. Disable it in quiet environments; adjust duration and volume only enough to be recognizable.
- **Minimize on close (default on)** keeps global shortcuts available after closing the main window. Disable it when the window close button should exit the application instead.
- **Check for updates automatically (default on)** is recommended for fixes, model/runtime compatibility, and security updates. Disable it only for deliberately managed or offline installations and check manually instead.
- **Disable weekly information dialog** hides the recurring information notice after you no longer need it; it does not disable functional or error messages.
- **Linux input automation status** is diagnostic information. X11-compatible input automation is supported; a pure Wayland session can restrict global shortcuts and text injection. If unavailable, use an X11 session or the compatibility mode offered by the desktop environment.

### Storage locations and retention

- **Transcription storage path**: Choose a reliable local folder. Use an encrypted location for sensitive dictation and make sure backup/synchronization software does not conflict with files that are still being written. A slow or intermittently available network drive can delay history operations.
- **Delete old transcriptions / maximum age**: Enable automatic retention when privacy policy or disk usage matters. Choose an age that still covers your realistic correction and retranscription window. Saved WAV files are normally the largest part of the history.
- **Model storage path**: Prefer a fast local SSD with enough free space. Removable and network drives make model loading less reliable and can turn a disconnected drive into an apparently missing model.
- **Use a custom data root / move all application data**: Useful for portable setups, controlled backups, or keeping large data off the system drive. Select a folder with appropriate permissions and free space, then restart when requested. This relocates local data; it does not encrypt it or upload it automatically.

## Real-Time Transcription

Real-time transcription is a preview while you are still speaking. The normal final transcription remains the authoritative result. Leave real-time mode disabled when a preview is not useful: that minimizes resource use and avoids preliminary words changing on screen.

### Choosing a mode

- **Block** repeatedly runs the main Whisper transcription model over overlapping audio. Choose it when you want the preview to resemble the final Whisper result and have a supported GPU with sufficient memory. It provides more context but generates substantial repeated GPU work.
- **Stream** uses a separate Sherpa-ONNX streaming model. Choose it for the earliest incremental feedback or when block mode is unavailable. Its preview can be rougher and supports only the languages listed in the settings; the final normal transcription can still differ.
- **Maximum display height** limits how much of the screen the preview may occupy. Increase it for long-form accessibility use; reduce it when the indicator covers the target application. It does not change recognition quality.

### Block parameters

The defaults are balanced and interdependent. Restore them before troubleshooting and change only one parameter at a time.

- **Window size (default 10 s)**: Increase it when sentence context is insufficient or long phrases change too much between snapshots. Larger windows take longer and use more compute/memory. Reduce it for faster individual updates on capable hardware, accepting less context.
- **Hop interval (default 3 s)**: Reduce it for more frequent preview updates; increase it when GPU load is too high. A smaller hop starts more transcription runs and does not make each run faster.
- **Overlap / context (default 20 s)**: Increase it when words at block boundaries are duplicated, omitted, or merged poorly. Reduce it to lower repeated work. Too little overlap removes evidence needed to reconcile adjacent snapshots.
- **Stability delay (default 6 s)**: Increase it when words are committed too early and later context would have corrected them. Reduce it when stable text appears too slowly, accepting more revisions.
- **Silence time limit (default 1000 ms)**: Reduce it when text should settle quickly after a pause. Increase it when natural hesitations split or finalize thoughts too early.
- **Additional sentence-boundary checks (default 2)**: Increase only when sentence transitions are repeatedly wrong and GPU headroom is available. Each extra shifted transcription costs time. Set it to 0 to disable the extra runs; the central boundary check still remains.
- **Shift factor (default 20%)**: Controls how far the additional verification windows move relative to the window size. Increase it when checking a wider area around a boundary helps; reduce it when nearby context is sufficient. It matters only together with additional checks.

### Stream parameters and cached models

- **Runtime**: **CPU** offers the broadest compatibility. **DirectML** can reduce latency on supported Windows GPUs but uses GPU resources that may also be needed by the main model.
- **Model variant**: Choose **Fast** for low latency and lower resource use. Choose **Accurate** when the preview quality matters more than its speed.
- **Sentence refinement window (1–8, default 2)**: A value of 1 gives the quickest sentence finalization. Larger values keep more sentence context for refinement but delay settling and increase work. The default is a practical balance.
- **Cached models**: Deleting an unused cached model frees disk space. If that language/runtime/model combination is selected later, it must be downloaded again before the preview is ready.

See [Real-Time Transcription](https://github.com/Appshines/Voice2Win/wiki/Real%E2%80%90Time-Transcription) for the complete workflow and availability requirements.

## AI Models

### Transcription engine and model

- **Whisper** is the general choice for broad language support and established model variants. **Parakeet** can be attractive when its supported languages and available hardware match your use case. Select based on your real recordings; star ratings and speed estimates are guidance, not a substitute for testing your microphone, language, and vocabulary.
- Larger or higher-quality models generally need more memory and time but can improve difficult audio. Start with the smallest model that is reliably accurate enough. A model that causes memory pressure or long queues can be less useful than a slightly smaller model that completes consistently.
- The model manager downloads and removes local model files. Do not delete a model still needed by a selected engine or offline workflow.

### Runtime assignment

- Assign **audio transcription** and **AI enhancement** independently. A GPU is usually best for repeated local work; CPU is the compatibility fallback but can be much slower. Splitting the two tasks across devices can avoid GPU-memory contention when both are used at the same time.
- For **Ollama** or **LM Studio**, select the server type, address, port, and loaded model. Use discovery only on a trusted network and verify that the chosen model is actually available on the server.
- A **remote AI server** or another Voice2Win computer can move work away from a weaker machine, but introduces network latency and sends the task's audio or text to that system. Use only trusted hosts and networks.
- **Share local runtime** only when another trusted Voice2Win installation needs it. Use a password, allow the port through the firewall only on the intended network profile, and disable sharing when it is no longer required. Connected-client and version warnings help identify unexpected or incompatible clients.

### AI enhancement parameters

- **Context size (default 4096)**: Increase it for long selected text, long instructions, or transformations that need more surrounding context. Larger context consumes more memory and can be slower. It does not automatically improve short corrections.
- **Maximum tokens (default 512)**: Increase it when long rewrites are cut off. Reduce it to bound response time and prevent unexpectedly long output. Normal dictation correction rarely needs a very large value.
- **Temperature (default 0.2)**: Low values are more repeatable and are best for correction, formatting, and preserving meaning. Raise it only for deliberately creative rewriting; higher values can change wording or facts more freely.
- **Minimum transcription length for AI enhancement (default 20 characters)**: Lower it when even very short phrases should be processed. Raise it to avoid model startup/latency and surprising rewrites for tiny inputs such as “yes” or a name.
- **System prompt**: This is the standing instruction for default AI enhancement. State the desired language, whether meaning and tone must be preserved, and that only the final text should be returned. Test prompt changes on non-critical text: an overly broad prompt can answer the dictation, translate it, or add explanations instead of correcting it.
- **Alternative AI model storage**: Use a fast local drive with adequate space. Copying existing models prevents another download; changing the folder alone does not make a missing or incompatible model usable.

See [AI Models and Hardware](https://github.com/Appshines/Voice2Win/wiki/AI-Models-and-Hardware) and [AI Enhancement](https://github.com/Appshines/Voice2Win/wiki/AI-Enhancement).

## Conversation Recording

- **Speaker-recognition model quality**: Prefer the higher-quality model when separating similar voices is important and the machine has enough memory/performance. Use a lighter model for long sessions on limited hardware. Downloaded models become selectable immediately.
- **Speaker separation sensitivity**: Start with **Default**. Increase it when two different but similar voices are repeatedly merged; the tradeoff is that one person's changing voice, distance, or microphone angle may be split into extra speakers. Reduce it when one person is repeatedly shown as several speakers; the tradeoff is that genuinely similar voices may be merged.
- **Speech detection sensitivity**: Increase it when clicks, room noise, or silent blocks are transcribed. Reduce it when quiet speakers are omitted. This gate decides whether a block is sent for transcription; an aggressively rejected block cannot be recovered by a more accurate transcription model.
- **Finalization pause (default 10 s, on the Conversation Recording page)**: Use a shorter pause when sections should close quickly after speakers stop. Use a longer pause for thoughtful discussions with long hesitations; results appear later, but one contribution is less likely to be split.
- **Expected speakers (Automatic by default, on the Conversation Recording page)**: Keep **Automatic** when participants can join or leave. Set the known count for a fixed meeting when automatic clustering produces the wrong number. A wrong fixed count can force unrelated voices together or split one voice to satisfy the requested count.

Speaker separation is probabilistic. Microphone distance, overlap, echoes, and changing background noise matter; manual speaker correction can still be necessary. See [Conversation Recording](https://github.com/Appshines/Voice2Win/wiki/Conversation-Recording).

## Client Connections

This developer-only section configures the separate desktop companion client that streams a microphone from another computer on the same local network.

- Enable the service only while client microphones are needed. Choose the network adapter that is reachable from the client; VPN and virtual adapters often produce a pairing address the other computer cannot reach.
- Keep the default port unless it conflicts with another service. If the client cannot connect, check the selected adapter, local firewall, and whether both systems are on the same trusted network before changing random ports.
- Treat the pairing URL/token as a secret. Anyone who can reach the service and has a valid token may attempt to connect. Regenerate or redistribute the URL after changing the adapter, address, port, or token.
- Connected-client status shows which clients are available and their capabilities. Audio is streamed from the client selected as the recording device; simply connecting a client does not make every connected microphone record at once.
- There is no cloud relay. This improves privacy but means routing, firewall, sleep mode, and Wi-Fi quality directly affect availability and latency.

See [Companion Client](https://github.com/Appshines/Voice2Win/wiki/Companion-Client).

## A practical troubleshooting order

1. Reproduce the problem in one target application with AI enhancement and real-time preview disabled.
2. For wrong words, fix microphone level/noise, select a fixed language, and test another transcription model before changing text-insertion settings.
3. For correct text that is inserted incorrectly, change the insertion method first, then the paste shortcut, then increase only the relevant delay.
4. For missing quiet speech, lower speech-detection sensitivity slightly; for noise interpreted as speech, raise it slightly.
5. For high load, disable real-time mode or increase its hop interval before reducing final transcription quality.
6. Restore defaults in the affected section if several changes have made the result difficult to interpret.
