# Voice Commands

Voice Commands map one or more spoken phrases to an action. Activate the global Voice Command shortcut, speak a configured phrase, and release or stop the recording. If the phrase is recognized, Voice2Win performs the assigned action.

## Supported actions

- Start a normal program.
- Run a command-line program with optional arguments and working directory.
- Run an npm command for a Node.js project.
- Open a folder.
- Open a document with its default application.
- Open a website in the default browser. If no scheme is entered, Voice2Win adds `https://`.
- Send a global keyboard shortcut.

## Create a command

Use **Add Command** in the Voice Command tab. The wizard has three steps:

1. **Speak or enter command texts** — add the main phrase and any alternatives. You can also record phrases with the current transcription model.
2. **Select command type** — choose the action and whether it should run silently without the small command window.
3. **Configure the target** — select the program, folder, document, website, or keyboard shortcut. Program actions can include launch parameters and a working directory.

A command can include alternative wording and known misrecognitions. Adding realistic variants improves matching without forcing you to remember one exact phrase.

## Keyboard-shortcut actions

You can capture all keys at once or enter them sequentially. Sequential capture is useful when pressing the complete combination immediately triggers another application or steals focus.

## Security confirmation

Commands that start programs or automate input can require confirmation before execution. Choose one of these modes:

- Show a dialog with a confirmation button.
- Require a second spoken confirmation phrase.

Multiple allowed spoken confirmations can be separated with commas. A pending confirmation expires if it is not completed.

## Recognition results

- A recognized command is shown before or while the action executes unless silent execution is enabled.
- If speech cannot be assigned to a command, you can add the recognized phrase as a new command or extend an existing command's phrase list.
- The configured-command list can be searched and each command can be edited or deleted.

## Recording modes and sounds

Voice Command uses the same Hold, Latch, or Hybrid double-tap behavior configured under **Settings → Key Combination**. It has its own start and stop sounds, volume, duration, and shortcut.

While Conversation Recording is active, global Speech to Text and Voice Command shortcuts are disabled to prevent competing microphone sessions.

> Platform note: Voice Commands and remote-access features are unavailable in sandboxed macOS builds where the operating system does not permit the required process launching or global automation.
