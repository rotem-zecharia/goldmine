# huggingface/speech-to-speech

Build voice agents with open-source models

## installation

Use CPython 3.11–3.14 (3.11 recommended):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install speech-to-speech
speech-to-speech local
```

Then talk: speak, pause, and the assistant answers through your speakers. Stop with `Ctrl+C`. The first run downloads the models, so give it a few minutes. On speakers, add `--echo-cancellation` so the assistant does not hear itself and you can still interrupt it by voice; headphones don't need it. See [echo cancellation](docs/echo-cancellation.md) for requirements and limits.

By default, `local` and `talk` show final user transcripts and streaming assistant
replies once, hiding backend transcript copies, routine logs, tool details, and protocol
events. User messages are yellow and assistant replies are green in a color-capable
terminal. Startup shows `Loading models…`, followed by `Ready — start speaking.` once
the audio devices are running and the session is configured. Routine model-loading
output is hidden; startup failures show their diagnostics. Runtime warnings and errors
remain visible.

For diagnostic output, add `--verbose`:

```bash
speech-to-speech local --verbose
```

Use `--verbose --log_level debug` for more detailed local logs. Raw event output
(`local --local_audio_print_json` or `talk --print-json`) also enables diagnostic output.

On Ubuntu, first install the audio libraries with `sudo apt-get install libportaudio2 libsndfile1`. The default Linux Qwen3-TTS wheel targets CUDA 12.8 and Ubuntu 24.04; see the [CUDA note](#cuda-note-for-qwen3-tts) for other systems. On Windows, activate the environment with `.venv\Scripts\Activate.ps1`.

The default installation has the following CI coverage:

| Platform | Supported CPython versions | Checks |
|---|---|---|
| Linux | 3.11, 3.12, 3.13, 3.14 | Full test suite and installed package smoke test |
| Apple Silicon macOS | 3.11, 3.12, 3.13, 3.14 | Installed package smoke test |

Optional model backends can have narrower Python requirements. Windows is not
covered by this compatibility matrix. Python 3.10 is no longer supported following
its end of life on October 1, 2026.

Kokoro is optional on every platform. On macOS, its Misaki dependency requires
Python <3.13, so use Python 3.11 or 3.12 with `speech-to-speech[kokoro]`.
The default Qwen3-TTS backend does not require Misaki. Python 3.15 is not yet
supported on any platform: ONNX Runtime lacks CPython 3.15 wheels, and the pinned macOS PyTorch
release also lacks them. Newer Python versions will be added after the default
dependencies and CI checks pass; the package's `requires-python` lower bound does
not promise compatibility with future Python releases.

The command picks local models for your platform:

| Platform | LLM | Plan for |
|---|---|---|
| Apple Silicon Mac | [Qwen3.5-4B 4-bit](https://huggingface.co/mlx-community/Qwen3.5-4B-4bit) via MLX LM | 16 GB of unified memory |
| Linux / Windows with NVIDIA | [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) via Transformers | 24 GB of VRAM |
| Other machines | Qwen3.5-4B via Transformers on CPU | Slow replies |

Speech recognition and synthesis run locally too. After the first run, everything works [offline](#offline-operation). To use another model, a llama.cpp server, or a hosted provider, see [LLM backends](#llm-backends).

### Connect your own app

`local` runs a server and a microphone client in one process. To run only the server:

```bash
speech-to-speech serve
```

It listens at `ws://127.0.0.1:8765/v1/realtime`. Connect with:

- the packaged audio client: `speech-to-speech talk --url ws://127.0.0.1:8765/v1/realtime`
- the [browser demo](./demo/README.md#quick-start-local)
- the optional [Open WebUI local example](./demo/openwebui/README.md), for saved text/voice chat with typed context updates during a call
- any client using the core OpenAI Realtime events; the OpenAI Agents SDK is tested over both transports (see [Realtime API](#realtime-api))
- [LiveKit Agents](./demo/livekit/README.md), as the age

## tools

| Command | Behavior | Use it when |
|---|---|---|
| `serve` | Runs the pipeline server over OpenAI Realtime WebSocket and WebRTC. | You are building an app or device against the API. |
| `talk --url <full-realtime-url>` | Runs the packaged microphone/speaker client. | You want to talk to an existing Realtime server. |
| `local` | Composes `serve` and `talk` in-process over loopback. | You want to run the server and talk to it from one command. |

`serve` binds to `127.0.0.1` by default; pass `--host 0.0.0.0` explicitly for network exposure. `local` always binds to loopback and connects the same packaged client at `ws://127.0.0.1:<port>/v1/realtime`.

The command only decides how the server and client run. Where replies are generated is set by `--llm_backend`, which is local by default for every command.

The packaged `local` client buffers 196 ms of received audio when using the
OpenAI-compatible TTS backend, which absorbs short delivery gaps from HTTP
speech inference. Other `local` backends and `talk` start playback immediately
by default. Use `--playback-buffer-ms <milliseconds>` to override either
default: a larger value resists stuttering but delays the start of each
response, while a smaller value starts sooner but is more sensitive to jitter.
This setting only controls the packaged Python client's speakers; browser and
other Realtime clients manage their own playback buffers.

For uneven TTS volume, set an RMS target on `serve` or `local`. Leveling is
off until you set the target. In YAML, use the same names without `--`
under the pipeline's `options`.

| Option | Range | Default | What it controls |
| --- | --- | --- | --- |
| `--tts_level_target_db` | −50 to −1 dBFS | Off | Approximate speech RMS level |
| `--tts_level_max_gain_db` | 0 to 9 dB | 9 dB | Maximum boost, including the first vowel |
| `--tts_level_attack_ms` | 1 to 10000 ms | 100 ms | How fast gain falls when speech gets louder |
| `--tts_level_release_ms` | 1 to 10000 ms | 100 ms | How fast gain recovers when speech gets quieter |

To preserve more contrast between quiet and loud lines, reduce the maximum
boost first. Try these options together for a gentler correction.

```sh
--tts_level_target_db -16 --tts_level_max_gain_db 3 --tts_level_attack_ms 50 --tts_level_release_ms 250
```

Each synthesized text chunk starts at unity gain. Attack and release are
time constants for gain changes. The 250 ms RMS meter and limits on the
rate of change can make the response slower. The leveler can turn loud
speech down by up to 2 dB. Short or very quiet lines may stay below target.
A quiet opening vowel can get up to 6 dB of boost sooner. A release longer
than 100 ms reduces that initial boost. Below −38 dBFS the meter holds its
estimate. Gain returns toward unity in gaps. Breaths or background hum
can still register as speech.

A separate limiter estimates peaks between samples within each available
block and caps 16 kHz sample peaks at −1 dBFS. Its timing stays fixed.
It never waits for a future block. Peaks after resampling or encoding can
differ.

By default, user speech interrupts the assistant: the server cancels the
response and the packaged client drops the audio it has queued. Pass
`talk --no-interrupt-response` or `local --local_audio_interrupt_response false`
to let the reply finish. The microphone stays open and your speech is still
transcribed, unlike `--block-mic-during-playback`, which stops sending
microphone audio. `talk --vad-threshold <0-1>` and
`local --local_audio_vad_threshold <0-1>` set the session VAD threshold;
without them the server's `--thresh` applies. A higher threshold can reduce false
triggers in a noisy room, but it cannot tell your voice apart from other people
talking nearby. See [Interruption Handling](./src/speech_to_speech/api/openai_realtime/README.md#interruption-handling)
for the session fields other clients send.

The packaged client can opt in to local Python tools with `talk --tool-module <module>` or `local --tool-module 
