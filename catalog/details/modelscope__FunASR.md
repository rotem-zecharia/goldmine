# modelscope/FunASR

Open-source speech recognition toolkit for training, inference, streaming ASR, VAD, punctuation, speaker diarization pipelines, and OpenAI-compatible/MCP serving.

## installation

[Speech models, Day 1](https://www.funasr.com/en/blog/speech-30-days/day-01.html). Transcribe six seconds of Mandarin with SenseVoice, check a place name and save a TXT file.

**[Transcribe your own recording or video in the browser](https://www.funasr.com/tools/sensevoice/)** with SenseVoice. Choose a WAV, MP3, M4A, MP4 or WebM file (0.25 seconds to 5 minutes, up to 32 MB). Codec support varies by browser. Files stay on your device. The first transcription downloads about 256 MB. Edit the text and save TXT, SRT or VTT. [Mirror](https://funaudiollm-sensevoice-web.static.hf.space/)

Found FunASR useful? [Star the project](https://github.com/modelscope/FunASR) so more builders can find it.

**[Watch the 24-second demo and get SenseVoice Offline](https://www.funasr.com/en/docs/sensevoice-offline.html#offline-download)** (245 MB ZIP). Extract the folder and open `index.html` in a desktop browser. The model is included, so you can transcribe and save subtitles without a connection.

**[Create SRT captions from an MP4 on CPU](./docs/cli.md#mp4-to-srt)** with `funasr chapters.mp4 --device cpu -f srt -o ./subs`. Try the nine-second sample and convert the result to WebVTT.

**One voice per channel?** [Listen to the left and right channels](https://funaudiollm-sensevoice-web.static.hf.space/?demo=stereo) or [export time-ordered SRT with L/R labels](./docs/cli.md#stereo-calls).

**[Create SRT subtitles offline on Windows 10/11 x64](https://www.funasr.com/en/deploy/llama-cpp.html#windows-subtitles)** · Verify the ZIP, extract it and open `FunASR.exe`. Drop in a WAV, MP3 or FLAC. The app includes SenseVoiceSmall and runs on CPU without Python.

### Native Transformers

For Fun-ASR-Nano transcription with the Hugging Face API, start with the [CPU quickstart for Transformers 5.17.0 or later](./docs/transformers_native.md). No FunASR toolkit or remote Python code is needed.

[Space](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · [Notebook](https://colab.research.google.com/github/QwenAudio/Fun-ASR/blob/main/examples/colab/fun_asr_nano_transformers.ipynb) · [Python / batch examples](https://github.com/QwenAudio/Fun-ASR/tree/main/examples/transformers)

### FunASR toolkit and pipelines

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/modelscope/FunASR/blob/main/examples/colab/funasr_quickstart.ipynb)

No local setup? Open the [Colab quickstart](./examples/colab/) to transcribe a public sample or upload your own audio in a browser.

Already have matching PyTorch and torchaudio builds? Skip the first command. For [Ascend NPU (中文)](./docs/ascend_npu.md), use the existing vendor environment and preview dependency changes first.

```bash
python -m pip install torch torchaudio
python -m pip install funasr
```

For GPU quickstarts, install the PyTorch and torchaudio wheels that match your
NVIDIA driver from [pytorch.org](https://pytorch.org/get-started/locally/)
before installing FunASR. After installation, confirm the GPU is visible:

```bash
python - <<'PY'
import torch
print(torch.cuda.is_available())
PY
```

Only use `device="cuda"` when this prints `True`; otherwise use `device="cpu"`
or reinstall PyTorch with the correct CUDA wheel.

**FunASR toolkit GPU example: Fun-ASR-Nano** (Chinese, English, Japanese, and Chinese dialect groups and regional accents; the separate native Transformers CPU path is linked above):

```python
from funasr import AutoModel

model = AutoModel(model="FunAudioLLM/Fun-ASR-Nano-2512", device="cuda")
result = model.generate(input="https://isv-data.oss-cn-hangzhou.aliyuncs.com/ics/MaaS/ASR/test_audio/asr_example_zh.wav")
print(result[0]["text"])
```

For the separate 31-language checkpoint, use
[Fun-ASR-MLT-Nano-2512](https://huggingface.co/FunAudioLLM/Fun-ASR-MLT-Nano-2512).
Language coverage is checkpoint-specific, so Nano and MLT-Nano should be treated as distinct model choices.

For a CPU-first example with five-language ASR plus emotion a

## features

FunASR is a toolkit: choose the task, checkpoint, and runtime separately.
Support in one model or adapter does not imply support in every serving backend.

| Task | Checkpoint or pipeline | Runtime entrypoint | Important limitation |
|---|---|---|---|
| Answer a predefined question about a clip | Qwen-Audio-Jev / Jev-Tiny | [Local Python SDK (Tiny on CPU, either model on CUDA)](./examples/qwen_audio_jev/README.md) · [Batch decisions with vLLM](./examples/qwen_audio_jev/README.md#jev-vllm) | Returns a decision rather than words or timestamps. |
| File transcription with emotion/event tags | SenseVoiceSmall | Python `AutoModel`, CPU or GPU | Five-language checkpoint; tags do not identify speakers. |
| LLM-based file transcription | Fun-ASR-Nano | `AutoModel`; split-engine `AutoModelVLLM` for the documented GPU path | Base Nano covers zh/en/ja and Chinese dialects/accents; timestamp support depends on checkpoint and path. |
| Broader multilingual transcription | Fun-ASR-MLT-Nano | Python `AutoModel` | Separate 31-language checkpoint; do not transfer its coverage to base Nano. |
| Browser microphone captions | SenseVoiceSmall | [FastRTC on CPU](examples/fastrtc/README.md) | Get one line after each pause. Test with a WAV file first. |
| Chunked live transcription | Paraformer-zh-streaming | Streaming SDK or runtime WebSocket service | Use the streaming checkpoint and per-session cache, not an offline checkpoint. |
| Speaker-aware file transcription | SenseVoiceSmall + FSMN-VAD + CAM++ | `AutoModel` with VAD and embedding clustering | Anonymous indices within a recording, not enrolled-speaker identification. |
| Joint text, timestamps, and speakers | MOSS-Transcribe-Diarize, third-party OpenMOSS | FunASR adapter or upstream backend in the MOSS guide | Offline, recording-local anonymous labels; no external VAD/speaker pipeline for its unified path. |
| Native CPU/edge transcription | Fun-ASR-Nano or SenseVoiceSmall GGUF | llama.cpp runtime | Requires matching converted weights; GGUF is not a Python `AutoModel` checkpoint. |

See the [Model Zoo](./model_zoo/readme.md) and [deployment matrix](./docs/deployment_matrix.md)
for checkpoint, interface, and licensing boundaries. Benchmark on your own audio
and hardware before choosing a runtime.

Trying FunASR for the first time? Use the [Colab quickstart](./examples/colab/) before setting up a local environment. Choosing a first model? Start with the [model selection guide](./docs/model_selection.md). Planning a switch from Whisper or a cloud ASR provider? Use the [migration guide](./docs/migration_from_whisper.md) and [benchmark example](./examples/migration/) to test representative audio, map features, and roll out safely.

---

## tools

Need a label rather than a transcript? [Identify an instrument with Qwen-Audio-Jev](./examples/qwen_audio_jev/README.md) and get a local JSON decision. For your own labels, [fine-tune Jev with FunASR](./examples/qwen_audio_jev/finetune/README.md).

> [Python tutorial](./docs/tutorial/README.md) · [SDK parameters and outputs](./docs/python_api.md) · [Training](./docs/training.md) · [Model registration](./docs/model_registration.md)

```python
from funasr import AutoModel

# Chinese production (VAD + ASR + punctuation + speaker)
model = AutoModel(model="paraformer-zh", vad_model="fsmn-vad", punc_model="ct-punc", spk_model="cam++", device="cuda")
result = model.generate(input="https://isv-data.oss-cn-hangzhou.aliyuncs.com/ics/MaaS/ASR/test_audio/asr_example_zh.wav", hotword="关键词 20")
