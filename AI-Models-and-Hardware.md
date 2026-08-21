# AI Models and Hardware

Voice2Win separates three kinds of model work. Understanding the difference makes artificial intelligence (AI) model and hardware settings much easier.

| Workload | Purpose | Technology |
| --- | --- | --- |
| Main transcription | Normal dictation, voice commands, block transcription, and retranscription | Whisper or Parakeet |
| Stream transcription | Very early interim results while recording | Separate Sherpa-ONNX online model |
| AI Enhancement | Revises or transforms text | Built-in Gemma model, Ollama, LM Studio, or a shared Voice2Win instance |

Parakeet is a main transcription engine, not a stream model.

## Whisper or Parakeet

### Whisper

OpenAI Whisper provides very good offline recognition across many languages. It uses more resources and is usually slower than Parakeet. Graphics-card acceleration is recommended for large models and real-time block transcription.

### Parakeet

NVIDIA Parakeet V3 is much more efficient and performs well on the main processor. It may be slightly less error-free than Whisper and supports a smaller language set. Select it when speed and lower resource use are more important than maximum multilingual coverage.

The **AI Models** settings show only models belonging to the selected engine. Use **Manage Models** to download or remove model files. The main window's Current Model list then selects among downloaded models.

## Runtime assignment

The **main processor (CPU) / graphics cards (GPU) and AI Model Assignment** table assigns Audio Transcription and AI Enhancement independently.

- **Main processor (CPU)** is the most compatible choice but may be slower.
- **Graphics card (GPU)** accelerates supported workloads and shows a performance warning if the chosen workload is likely to be slow or lacks enough graphics memory.
- **Ollama or LM Studio** can provide AI Enhancement from a local server. Enter its host and port, search the local Internet Protocol version 4 (IPv4) network if desired, refresh the model list, and select a reported model.
- **Shared Voice2Win instance** can provide audio transcription, AI Enhancement, or both from another computer.

Changing a runtime reloads the affected model in the background and can take some time.

## Acceleration by platform

- Whisper and built-in AI Enhancement use Vulkan graphics acceleration on Windows and Linux; macOS uses its native graphics path.
- Parakeet and Windows stream transcription use DirectML for graphics acceleration.
- The main processor remains available as a fallback.

Voice2Win deliberately avoids bundling CUDA runtimes because of their package size. A current graphics driver with Vulkan or DirectML support is more important than installing CUDA separately.

## Memory planning

Speech and AI models can be resident at the same time. Their combined memory requirement matters:

- If dedicated graphics memory is insufficient, choose smaller or more strongly quantized models.
- Assign one workload to the main processor and the other to the graphics card.
- Avoid loading a model whose warning estimates exceed available system or graphics memory; heavy paging can make the whole computer unresponsive.
- Use the alternative AI-model storage location when disk capacity, rather than memory, is the limitation.

## External AI servers

Ollama defaults to port `11434`; LM Studio defaults to port `1234`. Voice2Win queries the selected server's model list and sends enhancement prompts only to that configured server. Server availability, privacy, and model behavior are the responsibility of that server installation.

## Sharing a Voice2Win runtime

One Voice2Win computer can expose its currently loaded speech and AI models to other Voice2Win instances:

1. In **Settings → AI Models**, enable runtime sharing.
2. Choose a port and optionally a password.
3. On the other computer, add a shared Voice2Win instance, enter its computer name or IPv4 address, port, and password, or search the local network.
4. Assign Audio Transcription and/or AI Enhancement to the remote row.

Connected clients and last-use information are shown on the sharing computer. Keep versions aligned; a version mismatch can cause compatibility problems. An instance that is itself consuming a shared runtime cannot share that runtime onward.

This feature sends workload data across the configured network connection. Use a trusted network and a password when other users can reach the port.
