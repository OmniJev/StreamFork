<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="streamfork-logo.png">
  <img width="100%" src="streamfork-logo.gif" alt="StreamFork，一路音视频，多项独立判断">
</picture>

<p align="center"><a href="../../README.md">English</a> · <b>简体中文</b> · <a href="README_ja.md">日本語</a> · <a href="README_ko.md">한국어</a></p>

<p align="center">
  <img src="badges/arxiv.svg" alt="arXiv" title="链接待发布">
  <img src="badges/pypi.svg" alt="PyPI" title="链接待发布">
  <img src="badges/website.svg" alt="Website" title="链接待发布">
  <img src="badges/docs.svg" alt="Docs">
  <a href="../../LICENSE"><img src="badges/license.svg" alt="License: Apache-2.0"></a>
</p>

<p align="center">
  <img src="badges/cuda.svg" alt="NVIDIA CUDA">
  <img src="badges/cpu.svg" alt="CPU FP32">
  <img src="badges/python.svg" alt="Python 3.10+">
  <img src="badges/pytorch.svg" alt="PyTorch 2.6–2.8">
  <img src="badges/transformers.svg" alt="Transformers 4.57.6">
</p>

<p align="center"><a href="#动态">动态</a> · <a href="#快速开始">快速开始</a> · <a href="#示例">示例</a> · <a href="#模型推理">模型推理</a> · <a href="#选项">选项</a> · <a href="#许可证">许可证</a> · <a href="#引用">引用</a></p>

**StreamFork** 能同时关注一路实时音视频中的多个事件。新画面和声音只需编码一次，每个请求就能通过 **AV-Fork Attention** 独立读取共享的音视频历史和自己的提示词。一条提醒发出后，系统会继续监测其他事件。

<p align="center">
  <a href="figure-1.jpg"><img width="100%" src="figure-1.jpg" alt="图 1。四个决策分支共享同一段音视频。时间轴标出了汽笛声响起和火车进入画面的不同时刻。"></a>
  <sub>30.8 秒听到汽笛声，32.8 秒才看到火车。 · <a href="../../THIRD_PARTY_NOTICES">素材来源</a> · <a href="pexels.csv">Pexels</a></sub>
</p>

同时监测 16 个请求时，共享编码比各分支单独编码**快 8.36 倍**，计时不含生成回复。在四项逐题评测中，视觉 4B 监测器让 OneStreamer-4B 的调用次数**减少了 41.4%–99.4%**。在 OmniMMI-PA 上，首次回复落在规定时间内的比例从 **50.5% 升至 64.0%**。

## 动态

Code coming soon

## 快速开始

代码发布后，在仓库根目录运行以下命令。只需 **Python 3.10+** 和标准库，无需联网、显卡或模型权重。

~~~sh
export PYTHONPATH=src
python -m streamfork demo
python -m streamfork verify
python -m streamfork verify --report
~~~

`demo` 回放同一视频上的两条提醒请求。`verify` 核对八个基准和七项 X-Stream 对照实验的已保存结果。加上 `--report` 可核对表 2 和表 8 中的对比结果。

## 示例

在草莓奶昔回放中，StreamFork 每半秒更新一次，**一次推理同时处理 7 条请求**。系统在 **12.5 秒**提醒用户加了蜂蜜，随后继续观察，在 **32.5 秒**提醒用户奶昔已开始倒入杯中。

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="examples/smoothie.png">
  <img width="100%" loading="lazy" src="examples/smoothie.gif" alt="草莓奶昔。7 条请求共享一次视频更新，5 条触发了提醒，2 条始终未触发。">
</picture>

在煎蛋回放中，**两条提醒和四项场景判断**共用同一段视频历史。**75 秒**时，系统识别出锅铲，只发出装盘提醒，没有重复之前的下锅提醒。此时鸡蛋还在锅里，装盘提醒偏早。

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="examples/cooking.png">
  <img width="100%" loading="lazy" src="examples/cooking.gif" alt="煎蛋配吐司。38.5 秒触发下锅提醒，75 秒提前触发装盘提醒。">
</picture>

<sub>曲线与对应请求旁的圆点同色。圆环表示各类输入占用的缓存槽位，浅灰表示未用容量。时间均为原视频时间。</sub>

## 模型推理

在独立的 Python 环境中安装推理依赖，查看命令行参数。

~~~sh
python -m pip install -e '.[model]'
streamfork run --help
~~~

| 角色 | 模型 | 输入 |
| --- | --- | --- |
| 视觉监测器 | Qwen3-VL-4B | 视频 |
| 音视频监测器 | Qwen3-Omni-30B-A3B Thinker | 视频和音频 |
| 回答模型 | OneStreamer-4B 或兼容的 Qwen3 模型 | 选出的画面和文字 |

模型权重和预处理器需自行准备。使用训练后的监测器还需匹配的 StreamFork 适配器。监测器直接输出决策分数，生成画面描述或回答时可接入回答模型。

## 选项

| `streamfork run` | 用途 |
| --- | --- |
| `--watch` | 每添加一条请求，就重复使用一次。 |
| `--arch omni --audio` | 让 Omni 监测器同时接收音频。 |
| `--write` | 在默认的 `pa` 策略下选择值得记住的时刻。 |
| `--responder` | 加载本地模型，生成画面描述或回答。 |
| `--device cuda:0` | 使用支持 BF16 的显卡。默认在 CPU 上使用 FP32。 |

## 许可证

StreamFork 源代码采用 [Apache License 2.0](../../LICENSE)。模型、数据集与媒体素材的使用条款见 [THIRD_PARTY_NOTICES](../../THIRD_PARTY_NOTICES)。

## 引用

以下为当前审阅稿的暂定引用。

```bibtex
@misc{qin2026streamfork,
  title  = {{StreamFork}: Ultra-Fast Parallel Streaming Video Reasoning},
  author = {Qin, You and Li, Bobo and Zimmermann, Roger and Fei, Hao},
  year   = {2026},
  month  = dec,
  note   = {Technical report}
}
```
