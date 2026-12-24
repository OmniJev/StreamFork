<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="streamfork-logo.png">
  <img width="100%" src="streamfork-logo.gif" alt="StreamFork — ひとつの映像と音声から、複数のリクエストを個別に判断">
</picture>

<p align="center"><a href="../../README.md">English</a> · <a href="README_zh.md">简体中文</a> · <b>日本語</b> · <a href="README_ko.md">한국어</a></p>

<p align="center">
  <img src="badges/arxiv.svg" alt="arXiv" title="リンクは準備中です">
  <img src="badges/pypi.svg" alt="PyPI" title="リンクは準備中です">
  <img src="badges/website.svg" alt="Website" title="リンクは準備中です">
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

<p align="center"><a href="#ニュース">ニュース</a> · <a href="#クイックスタート">クイックスタート</a> · <a href="#実行例">実行例</a> · <a href="#推論">推論</a> · <a href="#オプション">オプション</a> · <a href="#ライセンス">ライセンス</a> · <a href="#引用">引用</a></p>

**StreamFork** は、ひとつの映像・音声ストリームで複数の出来事を同時に監視します。新しい映像と音声を一度だけエンコードし、**AV-Fork Attention** で各リクエストが共通の履歴と自分の指示だけを読み取ります。ひとつの通知を送った後も、残りの監視は続きます。

<p align="center">
  <a href="figure-1.jpg"><img width="100%" src="figure-1.jpg" alt="図 1。映像と音声を共有し、近づいてくる列車について四つの判断を並列に行います。時間軸には汽笛が鳴る時刻と列車が見える時刻を示しています。"></a>
  <sub>汽笛が鳴るのは 30.8 秒、列車が画面に入るのは 32.8 秒です。 · <a href="../../THIRD_PARTY_NOTICES">素材の出典</a> · <a href="pexels.csv">Pexels</a></sub>
</p>

16 件のリクエストを同時に監視した場合、個別にエンコードする場合に比べて監視処理が **8.36 倍** 高速になりました。応答生成の時間は含みません。リクエストごとに評価した 4 つのベンチマークでは、映像のみを使う 4B 監視モデルで OneStreamer-4B の呼び出し回数を **41.4%～99.4%** 削減しました。OmniMMI-PA で指定時間内に初回応答を返せた割合は **50.5% から 64.0%** に上がりました。

## ニュース

Code coming soon

## クイックスタート

コード公開後、リポジトリのルートで次のコマンドを実行します。**Python 3.10 以降** の標準ライブラリだけでオフラインで動作し、GPU やモデルの重みは不要です。

~~~sh
export PYTHONPATH=src
python -m streamfork demo
python -m streamfork verify
python -m streamfork verify --report
~~~

`demo` は 1 本の動画に対する 2 件の依頼を記録から再生します。`verify` は 8 つのベンチマークと X-Stream の 7 つの比較条件の保存済みスコアを検証します。`--report` を付けると表 2 と表 8 の比較結果を確認できます。

## 実行例

いちごスムージーの例では、StreamFork が 0.5 秒ごとに **1 回の推論で 7 件の依頼を同時に判定**します。はちみつをかけた時点（**12.5 秒**）で通知した後も、グラスに注ぐ瞬間（**32.5 秒**）まで監視を続けます。

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="examples/smoothie.png">
  <img width="100%" loading="lazy" src="examples/smoothie.gif" alt="いちごスムージー。1 回の映像更新を 7 件の依頼で共有し、5 件で通知が発生しました。">
</picture>

目玉焼きの例では、**2 件の通知依頼と 4 つの状況判断**で映像の履歴を共有します。**75 秒**の時点でフライ返しを認識し、調理開始の通知を繰り返さずに盛り付けだけを通知します。ただし、卵はまだフライパンの中にあり、盛り付けの通知は早すぎました。

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="examples/cooking.png">
  <img width="100%" loading="lazy" src="examples/cooking.gif" alt="目玉焼きトースト。38.5 秒に調理開始を通知し、75 秒に盛り付けを早めに通知しました。">
</picture>

<sub>曲線の色は各依頼の横にある点と対応します。リングは入力ごとのキャッシュ使用量を示し、薄いグレーは空き容量です。時刻は元の動画に対応しています。</sub>

## 推論

独立した Python 環境に推論用のライブラリをインストールし、利用できる引数を確認します。

~~~sh
python -m pip install -e '.[model]'
streamfork run --help
~~~

| 役割 | モデル | 入力 |
| --- | --- | --- |
| 映像の監視 | Qwen3-VL-4B | 映像 |
| 映像と音声の監視 | Qwen3-Omni-30B-A3B Thinker | 映像と音声 |
| 応答の生成 | OneStreamer-4B または互換性のある Qwen3 モデル | 選択したフレームとテキスト |

モデルの重みとプロセッサーはローカルに用意してください。学習済みの監視モデルには、対応する StreamFork アダプターも必要です。監視モデルはテキストを生成せずに判断をスコア化します。映像の説明や回答の生成には応答モデルを接続します。

## オプション

| `streamfork run` | 用途 |
| --- | --- |
| `--watch` | 同じストリームに対してリクエストの数だけ指定します。 |
| `--arch omni --audio` | Omni 監視モデルに音声を入力します。 |
| `--write` | 既定の `pa` ポリシーで記憶に残す場面を選びます。 |
| `--responder` | 映像の説明や回答を生成するローカルモデルを読み込みます。 |
| `--device cuda:0` | BF16 対応 GPU を使います。既定では CPU で FP32 を使います。 |

## ライセンス

StreamFork のソースコードには [Apache License 2.0](../../LICENSE) が適用されます。モデル、データセット、映像などの利用条件は [THIRD_PARTY_NOTICES](../../THIRD_PARTY_NOTICES) をご覧ください。

## 引用

以下は現時点の原稿に基づく暫定的な引用情報です。

```bibtex
@misc{qin2026streamfork,
  title  = {{StreamFork}: Ultra-Fast Parallel Streaming Video Reasoning},
  author = {Qin, You and Li, Bobo and Zimmermann, Roger and Fei, Hao},
  year   = {2026},
  month  = dec,
  note   = {Technical report}
}
```
