<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/streamfork-logo.png">
  <img width="100%" src="docs/assets/streamfork-logo.gif" alt="StreamFork — One stream. Independent decisions.">
</picture>

<p align="center"><b>English</b> · <a href="docs/assets/README_zh.md">简体中文</a> · <a href="docs/assets/README_ja.md">日本語</a> · <a href="docs/assets/README_ko.md">한국어</a></p>

<p align="center">
  <img src="docs/assets/badges/arxiv.svg" alt="arXiv" title="Link pending">
  <img src="docs/assets/badges/pypi.svg" alt="PyPI" title="Link pending">
  <img src="docs/assets/badges/website.svg" alt="Website" title="Link pending">
  <img src="docs/assets/badges/docs.svg" alt="Docs">
  <a href="LICENSE"><img src="docs/assets/badges/license.svg" alt="License: Apache-2.0"></a>
</p>

<p align="center">
  <img src="docs/assets/badges/cuda.svg" alt="NVIDIA CUDA">
  <img src="docs/assets/badges/cpu.svg" alt="CPU FP32">
  <img src="docs/assets/badges/python.svg" alt="Python 3.10+">
  <img src="docs/assets/badges/pytorch.svg" alt="PyTorch 2.6–2.8">
  <img src="docs/assets/badges/transformers.svg" alt="Transformers 4.57.6">
</p>

<p align="center"><a href="#news">News</a> · <a href="#quick-start">Quick start</a> · <a href="#examples">Examples</a> · <a href="#inference">Inference</a> · <a href="#options">Options</a> · <a href="#license">License</a> · <a href="#citation">Citation</a></p>

**StreamFork** monitors several requests on one live audio and video stream. It encodes each update once. With **AV-Fork Attention**, each request reads the shared history and its own prompt. When one alert goes out, the others stay active.

<p align="center">
  <a href="docs/assets/figure-1.jpg"><img width="100%" src="docs/assets/figure-1.jpg" alt="Figure 1. A shared audio and video stream supports four parallel decisions about the approaching train. The timeline distinguishes the whistle from the first sight of the train."></a>
  <sub>The whistle sounds at 30.8 s. The train comes into view at 32.8 s. · <a href="THIRD_PARTY_NOTICES">Media credits</a> · <a href="docs/assets/pexels.csv">Pexels</a></sub>
</p>

With 16 concurrent requests, monitoring was **8.36× faster** than encoding each branch separately. This excludes reply generation. In single-request evaluations, a visual 4B monitor reduced calls to OneStreamer-4B by **41.4%–99.4%** across four benchmarks. On OmniMMI-PA, timely first replies rose from **50.5% to 64.0%**.

## News

Code coming soon

## Quick start

After the code is released, run these commands from the repository root with **Python 3.10+**. They work offline with the standard library, without a GPU or model weights.

~~~sh
export PYTHONPATH=src
python -m streamfork demo
python -m streamfork verify
python -m streamfork verify --report
~~~

`demo` replays two requests on one video. `verify` checks saved scores for eight benchmarks and seven X-Stream controls. Add `--report` to check the comparisons in Tables 2 and 8.

## Examples

In the smoothie replay, StreamFork checks **seven requests in one pass** every half second. It signals when the honey goes in at **12.5 s** and keeps watching for the pour at **32.5 s**.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/examples/smoothie.png">
  <img width="100%" loading="lazy" src="docs/assets/examples/smoothie.gif" alt="Strawberry smoothie. Seven requests share one video update. Five trigger alerts and two stay silent.">
</picture>

In the fried egg replay, **two alert requests and four scene checks** share the same video history. At **75 s**, StreamFork identifies the spatula and sends the serving alert without repeating the frying alert. The egg is still in the pan, so the serving alert is early.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/examples/cooking.png">
  <img width="100%" loading="lazy" src="docs/assets/examples/cooking.gif" alt="Fried egg on toast. Frying triggers at 38.5 seconds. The serving alert comes early at 75 seconds.">
</picture>

<sub>Each curve matches the colored dot beside a request. The ring shows how many cache slots each input uses. Gray marks unused capacity. Times refer to the source videos.</sub>

## Inference

Install the model dependencies in a fresh Python environment, then inspect the available arguments.

~~~sh
python -m pip install -e '.[model]'
streamfork run --help
~~~

| Role | Model | Input |
| --- | --- | --- |
| Visual monitor | Qwen3-VL-4B | Video |
| Audio-video monitor | Qwen3-Omni-30B-A3B Thinker | Video and audio |
| Responder | OneStreamer-4B or a compatible Qwen3 model | Selected frames and text |

Provide local weights and processors. A trained monitor also needs its matching StreamFork adapter. The monitor scores decisions without generating text. Attach a responder for captions or replies.

## Options

| `streamfork run` | Purpose |
| --- | --- |
| `--watch` | Repeat for each request on the same stream. |
| `--arch omni --audio` | Feed the audio track to the Omni monitor. |
| `--write` | Select moments to remember under the default `pa` policy. |
| `--responder` | Load a local model to generate captions or answers. |
| `--device cuda:0` | Use a BF16-capable GPU. The default is CPU FP32. |

## License

StreamFork source code is licensed under the [Apache License 2.0](LICENSE). See [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES) for the terms covering models, datasets and media.

## Citation

Provisional citation for the current manuscript.

```bibtex
@misc{qin2026streamfork,
  title  = {{StreamFork}: Ultra-Fast Parallel Streaming Video Reasoning},
  author = {Qin, You and Li, Bobo and Zimmermann, Roger and Fei, Hao},
  year   = {2026},
  month  = dec,
  note   = {Technical report}
}
```
