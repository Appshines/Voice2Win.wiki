# Real-Time Transcription

Real-Time Transcription shows recognized text below the recording indicator while a recording is still in progress. Enable it under **Settings → Real-Time Transcription**, then choose exactly one mode.

## Block Transcription

Block Transcription reuses the selected main Whisper or Parakeet model. During recording, it transcribes overlapping audio windows, merges recognized words by their timestamps, and treats text as stable after it has remained consistent. When recording ends, Voice2Win adds the missing tail or performs a full fallback transcription if gaps were detected.

Advantages:

- Uses the same main transcription model and language selection as final transcription.
- Makes long dictations usable earlier without loading a separate streaming recognizer.
- Can run additional shifted checks around sentence boundaries to repair earlier block results.

Requirements and tradeoffs:

- Intended for graphics-card acceleration and may be unavailable when audio transcription is assigned to the main processor.
- Requires sufficient graphics memory for the selected model and overlapping work.
- More frequent or larger windows increase compute usage.

### Block settings

| Setting | Default | Effect |
| --- | ---: | --- |
| Window size | 10 seconds | Maximum audio duration seen by one main-model run. Larger windows add context but take longer. |
| Hop interval | 3 seconds | Time between new snapshots. Smaller values refresh more often and start more work. |
| Overlap / context | 20 seconds | Earlier audio included again for context and merging. |
| Stability delay | 6 seconds | How long new text must remain unchanged before it becomes stable. |
| Time limit during silence | 1000 milliseconds | Accepts pending stable text after this period without detected speech. |
| Additional sentence-boundary checks | 2 | Extra shifted checks per sentence boundary; zero disables the extra runs. |
| Shift factor | 20 percent | Controls how far the extra sentence windows are shifted. |

Use **Restore Defaults** if manual tuning makes the output slower or less stable.

## Stream Transcription

Stream Transcription runs a separate Sherpa-ONNX online recognizer in parallel with recording. It produces very early interim sentences, which the main transcription model then refines in overlapping groups.

Advantages:

- Earliest visible interim results.
- Can run on the main processor or, on Windows, with DirectML graphics-card acceleration.

Tradeoffs:

- Supports only languages for which a stream model exists in the current catalog.
- Raw interim recognition can be rougher than the final main-model result.
- Downloads and caches an additional model for each selected language or model variant.

### Stream settings

- **Runtime environment** — choose the main processor for compatibility or a Windows graphics card for speed.
- **Stream audio model** — **Faster** minimizes latency and loading time; **More accurate but slower** spends more compute for recognition quality.
- **Number of sentences refined together** — controls the overlapping main-model refinement window from 1 to 8 sentences; the default is 2.
- **Loaded stream audio models** — lists cached models and allows deletion. A deleted model downloads again when needed.

## Shared display setting

**Maximum text height below the recording indicator** limits real-time text to 10–90 percent of the screen height; the default is 50 percent. Longer text remains scrollable and follows the newest result until you scroll upward manually.

## Which mode should I choose?

- Choose **Block Transcription** when you want the main model's behavior and have enough graphics-card performance and memory.
- Choose **Stream Transcription** when the earliest possible interim text matters and your language is supported.
- Disable real-time transcription when you prefer the simplest pipeline and only need the final result after recording.
