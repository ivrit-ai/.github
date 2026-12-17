<!-- Draft for ivrit-ai/.github → profile/README.md (shown on https://github.com/ivrit-ai). Not published. -->

# ivrit.ai

ivrit.ai is a nonprofit initiative making Hebrew more accessible in AI. We provide Hebrew speech datasets, models, and free, high-quality transcription tools.

🌐 [Website](https://www.ivrit.ai/) · 🤗 [Hugging Face](https://huggingface.co/ivrit-ai) · 📦 [PyPI](https://pypi.org/project/ivrit/) · ▶️ [YouTube](https://youtube.com/@ivrit-ai-l2g) · 🗺️ [All projects](https://www.ivrit.ai/en/projects/)

## Start here

- **Transcribe without code:** [app.ivrit.ai](https://app.ivrit.ai/), free, in the browser and [on Android](https://play.google.com/store/apps/details?id=ai.ivrit.app).
- **Transcribe from Python:**

  ```
  pip install "ivrit[all]"
  ```

  ```python
  import ivrit

  model = ivrit.load_model(engine="faster-whisper", model="ivrit-ai/whisper-large-v3-turbo-ct2")
  result = model.transcribe(path="audio.mp3")
  print(result["text"])
  ```

- **Pick a model or dataset:** [huggingface.co/ivrit-ai](https://huggingface.co/ivrit-ai).
- **For AI agents:** [www.ivrit.ai/llms.txt](https://www.ivrit.ai/llms.txt).

## Main repositories

| Project | Repository | Live at |
|---|---|---|
| Python package | [ivrit-py](https://github.com/ivrit-ai/ivrit-py) | [PyPI: ivrit](https://pypi.org/project/ivrit/) |
| Transcription app | [ivrit-app](https://github.com/ivrit-ai/ivrit-app) | [app.ivrit.ai](https://app.ivrit.ai/) |
| WhatsApp bot (Eliezer) | [eliezer](https://github.com/ivrit-ai/eliezer) | [status.eliezer.ivrit.ai](https://status.eliezer.ivrit.ai/) |
| Live transcription | [live-transcribe](https://github.com/ivrit-ai/live-transcribe) | [live-transcribe.ivrit.ai](https://live-transcribe.ivrit.ai/) |
| Notifications | [communicator](https://github.com/ivrit-ai/communicator) | [communicator.ivrit.ai](https://communicator.ivrit.ai/) |
| Corpus search | [explore](https://github.com/ivrit-ai/explore) | [explore.ivrit.ai](https://explore.ivrit.ai/) |
| Model training | [asr-training](https://github.com/ivrit-ai/asr-training) | [Models on HF](https://huggingface.co/ivrit-ai/models) |
| Text recording | [crowd-recital](https://github.com/ivrit-ai/crowd-recital) | [recital.ivrit.ai](https://recital.ivrit.ai/) |
| Handwriting collection | [ivrit-handwriting-collection](https://github.com/ivrit-ai/ivrit-handwriting-collection) | [writeme.ivrit.ai](https://writeme.ivrit.ai/), [collect-handwriting.ivrit.ai](https://collect-handwriting.ivrit.ai/) |
| Handwriting transcription | [transcriptor](https://github.com/ivrit-ai/transcriptor) | [transcriptor.ivrit.ai](https://transcriptor.ivrit.ai/) |
| Handwriting OCR leaderboard | [ocr-eval](https://github.com/ivrit-ai/ocr-eval) | [Leaderboard on HF](https://huggingface.co/spaces/ivrit-ai/hebrew-handwriting-ocr-leaderboard) |
| Transcription leaderboard | [hebrew-asr-bench](https://github.com/ivrit-ai/hebrew-asr-bench) | [Leaderboard on HF](https://huggingface.co/spaces/ivrit-ai/hebrew-transcription-leaderboard) |

## License

Models are released under Apache-2.0. Datasets are released under [the ivrit.ai license](https://www.ivrit.ai/en/the-license/), which allows training AI models, including commercial ones, and academic research. See [the license FAQs](https://www.ivrit.ai/en/license-faqs/).

## Join and support

- **Contribute data:** [record text](https://recital.ivrit.ai/), [copy a passage by hand](https://writeme.ivrit.ai/) or [transcribe handwritten lines](https://transcriptor.ivrit.ai/).
- **Community:** [WhatsApp updates](https://chat.whatsapp.com/CcwpHSezjbQCRvUGuubtkN) · [technical WhatsApp group](https://chat.whatsapp.com/Bpf5DsndFwh9C3Rclk2Oul)
- **Donate:** [Patreon](https://www.patreon.com/ivrit_ai) · [PayBox](https://links.payboxapp.com/QzVhOJJAzVb)
- **Contact:** [info@ivrit.ai](mailto:info@ivrit.ai)

## Cite

- Marmor, Lifshitz, Snapir, Misgav. *Building an Accurate Open-Source Hebrew ASR System through Crowdsourcing.* Interspeech 2025. [doi:10.21437/Interspeech.2025-460](https://doi.org/10.21437/Interspeech.2025-460)
- *ivrit.ai: A Comprehensive Dataset of Hebrew Speech for AI Research and Development.* [arXiv:2307.08720](https://arxiv.org/abs/2307.08720)
- *VoxKnesset: A Large-Scale Longitudinal Hebrew Speech Dataset for Aging Speaker Modeling.* [arXiv:2603.01270](https://arxiv.org/abs/2603.01270)

## Yiddish

We also release Yiddish transcription models, such as [yi-whisper-large-v3-turbo](https://huggingface.co/ivrit-ai/yi-whisper-large-v3-turbo), and Yiddish datasets: [volunteer readings](https://huggingface.co/datasets/ivrit-ai/crowd-recital-yi) and [WhatsApp voice messages](https://huggingface.co/datasets/ivrit-ai/crowd-whatsapp-yi).
