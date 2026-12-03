# modelscope/FunClip

FunASR-powered video transcription, subtitle generation, and LLM-assisted clipping tool with a local Gradio UI.

## installation

### Python env install

Use a separate Python environment for FunClip. The commands below use Python 3.12; install a matching PyTorch/torchaudio pair for your platform before the remaining requirements. See the [installation and troubleshooting guide](docs/installation.md#english) for the Linux CPU recipe, Windows activation and certificate errors.
```shell
git clone https://github.com/modelscope/FunClip.git
cd FunClip
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python funclip/launch.py --help
```

Keep this environment on the repository's **Transformers 4.x** requirements. Nano's separate native **Transformers 5.x** quickstart is not an upgrade command for an existing FunClip installation.

For a packaged installation, open the [latest published release](https://github.com/modelscope/FunClip/releases/latest). Download its numbered `FunClip-*.tar.gz` or `FunClip-*.zip` and `SHA256SUMS` from the **same release**. The [2.2.2 source notes](docs/releases/v2.2.2.md) describe the stage-2 video export and upload-page fixes; the older v2.2.1 archives do not contain them. These are source archives, not bundled model weights.

FunClip v2.2.1 keeps the supported Gradio 4 runtime and renders built-in subtitles with Pillow so the selected foreground color survives video encoding. Existing installations should run `python -m pip install -U -r requirements.txt` inside their FunClip environment before restarting.

FunClip's current model and subtitle compatibility paths require `funasr>=1.4.9`. This includes the MOSS vLLM adapter, long-audio generation controls, normalized `sentence_info` speaker segments, and the earlier SenseVoice and realtime fixes. If you installed FunClip before this requirement was updated, run `python -m pip install -U "funasr>=1.4.9"` before starting the Gradio service. [Release notes](https://github.com/modelscope/FunASR/releases/tag/v1.4.9) · [PyPI](https://pypi.org/project/funasr/1.4.9/)

### Burn Chinese subtitles into a video

The current source tree includes Noto Sans CJK SC Medium and its [font license](font/OFL.txt). The built-in Pillow renderer needs no separate font download, ImageMagick installation, or security policy changes. This applies to subtitle rendering only; model weights and video encoding dependencies are separate.

ImageMagick is only needed for the legacy demo or a custom MoviePy 1.x `TextClip` workflow.

<a name="Usage"></a>
## Use FunClip

### A. Use FunClip as local Gradio Service
#### Make your first clip from a spoken line

From the root of this source checkout, activate the FunClip environment from **Install**. Have a short video you are allowed to process and the corresponding Paraformer models ready. For Mandarin speech run:
```shell
python funclip/launch.py --no-examples
```

For English speech add `-l en` and use the English model. Open `http://127.0.0.1:7860` on the same machine. The server stays local by default; no public share link or LLM key is needed. `--no-examples` skips downloading the hosted demo media, not model weights. A first model download needs permission and network access. Older source archives without this option need a newer checkout; check with `python funclip/launch.py --help`.

1. Choose your video in **Video Input**. A preview means the file is loaded, not transcribed. Click **ASR** and wait for text in **Recognition Result**.
2. In **Text/Speaker Clipping**, copy one continuous phrase from that result into **Text to Clip**. Click **Clip**. Choose **Clip+Subtitles** instead to burn captions into the video.
3. Play **Video Clipped** and check the clipped SRT against the phrase you chose. Its times refer to the clip. If the clipping log reports no match, copy the words from this transcript, not from memory.

For a speaker selection, use the recognition button with speaker labels and enter the returned speaker ID rather than a phrase. To use the hosted demo gallery instead of your own file, omit `--n

## configuration

MOSS_API_KEY=replace-me python funclip/launch.py --model moss
```

MOSS performs segmentation and speaker diarization end to end. Its `spkS01`, `spkS02`, ... values are anonymous speaker labels within the current recording; the model does not identify a known person, verify an enrolled voiceprint, or guarantee label continuity across separate recordings. Do not attach an external `vad_model` or `spk_model`, because chunking would break consistent speaker assignment within the recording. Its timestamps are segment-level: SRT, speaker clipping, and LLM timestamp clipping are supported, while precise arbitrary text clipping still requires Paraformer's token timestamps. FunClip currently exposes the vLLM path because it is compatible with the standard Transformers 4.x environment and has an end-to-end tested OpenAI transcription contract.

If you only need offline speech transcription on CPU or edge devices and do not need FunClip's video clipping UI, use the FunASR llama.cpp / GGUF runtime instead: [funasr.com/llama-cpp](https://www.funasr.com/llama-cpp.html) · [Fun-ASR-Nano-GGUF](https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-GGUF) · [SenseVoiceSmall-GGUF](https://huggingface.co/FunAudioLLM/SenseVoiceSmall-GGUF).

Follow the guide below to explore LLM based clipping:

<img src="docs/images/LLM_guide.png" width=360/>

#### Using OrcaRouter as your LLM gateway (optional)

Besides the transcript-based LLMs above, FunClip can route LLM-assisted clipping through [OrcaRouter](https://www.orcarouter.ai), an OpenAI-compatible smart-routing gateway. Select any `orcarouter/` model in the **LLM Model Name** dropdown (`orcarouter/auto` routes each request to the best model for the task), paste an OrcaRouter API key in the **APIKEY** box, and click 'LLM Inference' — FunClip sends the transcript and prompts to `https://api.orcarouter.ai/v1/chat/completions`, and the returned segments work with the existing 'AI Clip' button unchanged.

OrcaRouter exposes one endpoint for all frontier and open-weight models, so you can switch routing targets without changing FunClip. It also offers gateway-level, zero-trust controls for AI agents on the same endpoint. Enforcement follows the Guardrail or Firewall policy attached to the relevant scope for prompts, responses, and tool calls that traverse the gateway; select the documented `tight` posture to enable default-deny behavior. Enforcement is opt-in — this integration supplies only the base URL, API key, and model, and does not attach a policy by itself. Apply a policy via the [security quickstart](https://docs.orcarouter.ai/security/concepts/quickstart); see [Guardrails](https://docs.orcarouter.ai/features/guardrails#scoping-and-the-workspace-default) and [Firewall](https://docs.orcarouter.ai/features/firewall#scoping-and-resolution) for how coverage is scoped.

Set `ORCAROUTER_API_KEY` (and optionally `ORCAROUTER_API_BASE`, which defaults to `https://api.orcarouter.ai/v1`) instead of pasting the key into the UI if you prefer environment-based configuration. A key is available at https://www.orcarouter.ai.

#### Using Cheaper Inference as your LLM gateway (optional)

FunClip can also send LLM-assisted clipping through [Cheaper Inference](https://cheaperinference.com), an OpenAI-compatible LLM gateway. One API key gives access to models from several labs. Select any `cheaperinference/` model in the **LLM Model Name** dropdown, paste a Cheaper Inference API key in the **APIKEY** box, and click 'LLM Inference'. FunClip removes the `cheaperinference/` prefix and sends the transcript and prompts to `https://api.cheaperinference.com/v1/chat/completions`. The returned segments work with the existing 'AI Clip' button.

Set `CHEAPER_INFERENCE_API_KEY` (and optionally `CHEAPER_INFERENCE_API_BASE`, which defaults to `https://api.cheaperinference.com/v1`) instead of pasting the key into the UI if you prefer environment-based configuration. A key is available at https://cheaperinference.com/signup.

#### Content-aw

## tools

mkdir -p examples
wget "https://huggingface.co/spaces/R1ckShi/FunClip/resolve/main/examples/2022%E4%BA%91%E6%A0%96%E5%A4%A7%E4%BC%9A_%E7%89%87%E6%AE%B5.mp4" -O "examples/2022云栖大会_片段.mp4"

# step1: Recognize
python funclip/videoclipper.py --stage 1 \
                       --file examples/2022云栖大会_片段.mp4 \
                       --output_dir ./output
# now you can find recognition results and entire SRT file in ./output/
# step2: Clip
python funclip/videoclipper.py --stage 2 \
                       --file examples/2022云栖大会_片段.mp4 \
                       --output_dir ./output \
                       --dest_text '我们把它跟乡村振兴去结合起来，利用我们的设计的能力' \
                       --start_ost 0 \
                       --end_ost 100 \
                       --output_file './output/res.mp4'
```

**Version:** The exact output paths and exit behavior below require [commit 7c63759 or later](https://github.com/modelscope/FunClip/tree/7c63759dee98c74635dcc8e388299f88bb183239). The v2.2.1 release archives predate this fix.

For this **stage-2 video** command, exit code 0 means both `./output/res.mp4` and `./output/res.srt` were written. Choose a fresh output name: an existing MP4 or SRT is not overwritten when you specify `--output_file`. If no text matches, the command exits nonzero without creating either file. Copy the words from the saved transcript before retrying.

**Clipping an audio file instead (current source):** Run stage 1 on your recording first. Then reuse that same file and state directory. For example, if the recording is `talk.wav` and the saved transcript contains “later”:

```sh
python funclip/videoclipper.py --stage 2 --lang en --file talk.wav --output_dir ./output --dest_text later --output_file ./output/quote.wav
```

This step reads the saved timing; it does not run recognition again. Success writes both `quote.wav` and `quote.srt`. Without `--output_file`, the names are `result.wav` and `result.srt` in the state directory. Neither name may already exist. A missing match or offsets that leave no audio cause a nonzero exit, not an export of the original recording. Check your selection or choose a fresh output name before retrying.

<a name="Community"></a>
## Community Communication🍟

FunClip was first open-sourced by the FunASR team, and useful PRs are welcome.

For questions, ideas, and community projects, use [GitHub Discussions](https://github.com/modelscope/FunClip/discussions). You do not need to join a chat group to participate.

The archived images `docs/images/dingding.png` and `docs/images/wechat.png` are expired invitations, not current joining links. The DingTalk image states an expiry of April 22, 2025; the WeChat image states a seven-day validity ending July 15. No replacement group invitation has been verified here.

## Ecosystem

FunClip is part of the **FunAudioLLM** family:

| Project | Description | Stars |
|---------|-------------|-------|
| [FunASR](https://github.com/modelscope/FunASR) | Industrial speech recognition toolkit — VAD, ASR, punctuation, diarization | [![](https://img.shields.io/github/stars/modelscope/FunASR?style=social)](https://github.com/modelscope/FunASR) |
| [Fun-ASR-Nano](https://github.com/QwenAudio/Fun-ASR) | End-to-end LLM-based ASR — flagship and separate 31-language MLT checkpoints, streaming, hotwords ([HF model](https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-2512)) | [![](https://img.shields.io/github/stars/QwenAudio/Fun-ASR?style=social)](https://github.com/QwenAudio/Fun-ASR) |
| [SenseVoice](https://github.com/QwenAudio/SenseVoice) | Multilingual speech understanding — ASR + emotion + audio events ([HF model](https://huggingface.co/FunAudioLLM/SenseVoiceSmall)) | [![](https://img.shields.io/github/stars/QwenAudio/SenseVoice?style=social)](https://github.com/QwenAudio/SenseVoice) |
| [CosyVoice](https://github.com/QwenAudio/CosyVoice) | Natural speech generation — multi-language, zero-shot cloning | [![](https://img.shields.io/github/stars/QwenAudio/CosyVoice?style=social)](http
