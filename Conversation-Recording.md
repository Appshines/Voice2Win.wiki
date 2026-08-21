# Conversation Recording

Conversation Recording captures a discussion with multiple people, transcribes speech, and assigns contributions to detected speakers. The feature uses separate speaker-recognition models in addition to the normal transcription model.

## Prepare the feature

1. Open **Settings → Conversation Recording**.
2. Select a speaker-recognition model.
3. Use **Manage Models** to download the required files.
4. Return to the Conversation Recording tab and enable recording.

The available model families have different license and quality characteristics:

- **Standard** uses Pyannote Segmentation 3.0 with CAM++ embeddings. It is compact and uses permissive MIT/Apache 2.0 licenses suitable for commercial use.
- **High quality** uses Reverb Diarization with NVIDIA TitaNet-Large embeddings for stronger speaker separation. Its model license permits non-commercial use only.

Check the model license before choosing it for professional or commercial recordings.

## During a conversation

- **Pause in seconds for a new section** controls when a pause starts a new conversation section.
- **Expected speakers** can be left on Automatic or set to a known number when appropriate.
- Live and finalized sections show their current state.
- Detected speakers receive generic names such as Speaker 1 until you rename them.
- You can rename sections, rename speakers, and reassign a passage to another speaker.

Global dictation and voice-command shortcuts are disabled while conversation recording is active.

## Sensitivity settings

**Speaker separation sensitivity** changes how readily similar voices are split:

- Lower sensitivity tends to merge similar voices.
- Higher sensitivity distinguishes similar voices more aggressively but may create extra speakers.

**Speech detection sensitivity** controls the volume threshold for treating a detected block as speech. Higher values reject clicks and background noise more strongly; lower values detect quieter speech.

## Working with the result

- Copy an individual contribution.
- Delete a passage or a whole section.
- Open the full conversation and optionally include timestamps.
- Clear the complete conversation history when you no longer need it.

## Optional fact checking

Enable fact checking to let the configured local artificial intelligence (AI) Enhancement model identify checkable claims and compare them with Wikipedia evidence. Verdicts can be Accurate, Partly accurate, Inaccurate, or Unverifiable and include a confidence value and source links.

Privacy boundary: the conversation text is processed by the configured AI runtime. With a built-in model this stays local. Only short encyclopedia search terms—not the conversation itself—are sent to Wikipedia. Fact checking requires AI Enhancement to be configured.

Speaker recognition is probabilistic. Treat speaker assignments and fact-check verdicts as assistance, not as authoritative records.
