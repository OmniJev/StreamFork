<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="streamfork-logo.png">
  <img width="100%" src="streamfork-logo.gif" alt="StreamFork — 하나의 스트림에서 여러 요청을 독립적으로 판단합니다">
</picture>

<p align="center"><a href="../../README.md">English</a> · <a href="README_zh.md">简体中文</a> · <a href="README_ja.md">日本語</a> · <b>한국어</b></p>

<p align="center">
  <img src="badges/arxiv.svg" alt="arXiv" title="링크 준비 중">
  <img src="badges/pypi.svg" alt="PyPI" title="링크 준비 중">
  <img src="badges/website.svg" alt="Website" title="링크 준비 중">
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

<p align="center"><a href="#소식">소식</a> · <a href="#빠른-시작">빠른 시작</a> · <a href="#실행-예시">실행 예시</a> · <a href="#추론">추론</a> · <a href="#옵션">옵션</a> · <a href="#라이선스">라이선스</a> · <a href="#인용">인용</a></p>

**StreamFork**는 하나의 실시간 영상과 음성에서 여러 사건을 동시에 모니터링합니다. 새로 들어온 영상과 소리를 한 번만 인코딩합니다. **AV-Fork Attention**을 통해 각 요청은 공통 기록과 자신의 지시문만 읽습니다. 한 요청에 대한 알림을 보낸 뒤에도 나머지 요청은 계속 처리합니다.

<p align="center">
  <a href="figure-1.jpg"><img width="100%" src="figure-1.jpg" alt="그림 1. 동일한 영상과 음성을 바탕으로 다가오는 기차에 대해 네 가지 판단을 병렬로 내립니다. 시간축에는 기적이 울릴 때와 기차가 처음 보일 때가 표시되어 있습니다."></a>
  <sub>30.8초에 기적이 울리고 32.8초에 기차가 화면에 나타납니다. · <a href="../../THIRD_PARTY_NOTICES">자료 출처</a> · <a href="pexels.csv">Pexels</a></sub>
</p>

요청 16개를 동시에 처리할 때 요청별로 따로 인코딩한 경우보다 모니터링 속도가 **8.36배** 빨라졌습니다. 응답 생성 시간은 제외했습니다. 요청을 하나씩 평가한 벤치마크 4개에서는 영상만 입력받는 4B 모니터를 사용해 OneStreamer-4B 호출 횟수를 **41.4%~99.4%** 줄였습니다. OmniMMI-PA에서 첫 응답이 지정된 시간 안에 도착한 비율은 **50.5%에서 64.0%로** 높아졌습니다.

## 소식

Code coming soon

## 빠른 시작

코드 공개 후 저장소 루트에서 다음 명령을 실행하세요. **Python 3.10 이상**의 표준 라이브러리만 있으면 GPU나 모델 가중치 없이 오프라인으로 실행할 수 있습니다.

~~~sh
export PYTHONPATH=src
python -m streamfork demo
python -m streamfork verify
python -m streamfork verify --report
~~~

`demo`는 한 영상에 대한 두 요청의 처리 기록을 재생합니다. `verify`는 벤치마크 8개와 X-Stream 대조 실험 7개의 저장된 점수를 검증합니다. `--report`를 추가하면 표 2와 표 8의 비교 결과를 확인할 수 있습니다.

## 실행 예시

딸기 스무디 예시에서 StreamFork는 0.5초마다 **한 번의 추론으로 요청 7개를 동시에 확인합니다**. **12.5초**에 꿀을 뿌렸다고 알린 뒤에도 나머지 요청을 계속 확인해 **32.5초**에 스무디를 잔에 붓는 순간을 알립니다.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="examples/smoothie.png">
  <img width="100%" loading="lazy" src="examples/smoothie.gif" alt="딸기 스무디. 요청 7개가 한 번의 영상 업데이트를 공유하며 그중 5개에서 알림이 발생합니다.">
</picture>

달걀 프라이 예시에서는 **알림 요청 2개와 장면 판단 4개**가 같은 영상 기록을 공유합니다. **75초**에 뒤집개를 인식하고 조리 시작 알림을 반복하지 않은 채 토스트에 올리는 동작만 알립니다. 다만 달걀이 아직 팬 안에 있어 두 번째 알림은 조금 빨랐습니다.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="examples/cooking.png">
  <img width="100%" loading="lazy" src="examples/cooking.gif" alt="달걀 프라이 토스트. 38.5초에 조리 시작을 알리고 75초에 토스트에 올리는 동작을 미리 알립니다.">
</picture>

<sub>곡선과 해당 요청 옆의 점은 같은 색입니다. 원형 그래프는 입력별 캐시 사용량을 나타내며 연한 회색은 남은 공간입니다. 시간은 원본 영상 기준입니다.</sub>

## 추론

별도의 Python 환경에 추론용 라이브러리를 설치한 뒤 명령줄 인수를 확인하세요.

~~~sh
python -m pip install -e '.[model]'
streamfork run --help
~~~

| 역할 | 모델 | 입력 |
| --- | --- | --- |
| 영상 모니터 | Qwen3-VL-4B | 영상 |
| 영상·음성 모니터 | Qwen3-Omni-30B-A3B Thinker | 영상과 음성 |
| 응답 모델 | OneStreamer-4B 또는 호환되는 Qwen3 모델 | 선택한 프레임과 텍스트 |

모델 가중치와 프로세서는 로컬에 준비하세요. 학습된 모니터를 사용하려면 해당 모델에 맞는 StreamFork 어댑터도 필요합니다. 모니터는 텍스트를 생성하지 않고 판단 결과를 점수로 출력합니다. 장면 설명이나 답변을 생성하려면 응답 모델을 연결하세요.

## 옵션

| `streamfork run` | 기능 |
| --- | --- |
| `--watch` | 같은 스트림에서 처리할 요청마다 한 번씩 지정합니다. |
| `--arch omni --audio` | Omni 모니터에 음성을 함께 입력합니다. |
| `--write` | 기본 `pa` 정책에서 기억할 장면을 고릅니다. |
| `--responder` | 장면 설명이나 답변을 생성할 로컬 모델을 불러옵니다. |
| `--device cuda:0` | BF16을 지원하는 GPU를 사용합니다. 기본값은 CPU FP32입니다. |

## 라이선스

StreamFork 소스 코드에는 [Apache License 2.0](../../LICENSE)이 적용됩니다. 모델, 데이터셋, 미디어의 이용 조건은 [THIRD_PARTY_NOTICES](../../THIRD_PARTY_NOTICES)를 참고하세요.

## 인용

현재 원고를 기준으로 한 임시 인용 정보입니다.

```bibtex
@misc{qin2026streamfork,
  title  = {{StreamFork}: Ultra-Fast Parallel Streaming Video Reasoning},
  author = {Qin, You and Li, Bobo and Zimmermann, Roger and Fei, Hao},
  year   = {2026},
  month  = dec,
  note   = {Technical report}
}
```
