# 인과추론 3: Hvme Causal AI 쿡북 with Python

<img src="https://github.com/no-wave/hvme-causal-ai/blob/main/causal-inference3.png" width="500" height="707"/>


『인과추론 3: Hvme Causal AI 쿡북 with Python』의 실습 저장소입니다. 책의 장마다 Jupyter 노트북이 하나씩 있습니다.

이 책은 오픈소스 인과 AI 라이브러리 [hvme](https://github.com/namuax/hvme)(「흄」으로 읽음) 0.1.2를 씁니다. hvme는 인과 지식을 그래프 파일(HCG)에 담고 계산은 모두 기호 인과 엔진에 맡깁니다. 언어 모델은 문서·질문·답 사이의 번역만 합니다. 실습은 이 흐름을 따라 표와 문서에서 인과 그래프를 만들고, 검증하고, 효과를 식별·추정·반박한 뒤 자연어 질문과 에이전트로 넓혀 갑니다.

데모 시나리오는 참 그래프와 참값을 알고 있어서 실습 결과가 맞았는지 바로 대조할 수 있습니다. 대부분의 노트북은 GPU, API 키, 모델 내려받기 없이 노트북 CPU에서 몇 초에서 몇 분 안에 끝납니다.

## 시리즈

| 권 | 제목 | 실습 저장소 |
|---|---|---|
| 1 | 인과추론 1: Causal Inference & ML Python 쿡북 | [no-wave/causal-inference-ml](https://github.com/no-wave/causal-inference-ml) |
| 2 | 인과추론 2: LLM Causal Agent Python 쿡북 | [no-wave/causal-llm-agent](https://github.com/no-wave/causal-llm-agent) |
| 3 | 인과추론 3: Hvme Causal AI 쿡북 with Python | https://github.com/no-wave/hvme-causal-ai/ 이 저장소 |

## 폴더 구성

```
hvme-causal-ai/
├── README.md
├── LICENSE                          # Apache License 2.0
├── requirements.txt                 # 실습 의존성(hvme 0.1.2 고정)
├── book.yaml                        # 저장소 루트 표지. 노트북이 이 파일로 루트를 찾는다
├── 01_Setup_And_Environment.ipynb   # 장별 실습 노트북 26개(실행 결과 포함)
├── …
├── 25_Bring_Your_Own_Data.ipynb
├── A1_Gym_Generate.ipynb            # 부록 A
└── work/                            # HVME_HOME. 실행하면 그래프와 검증 결과가 여기에 쌓인다
    └── ch18/                        # 18장이 읽는 인과 LM 실행 기록 두 개(저장소에 포함)
```

노트북은 저장소 루트에 있습니다. 노트북은 `book.yaml`이 있는 이 폴더를 기준으로 그 아래 `work/`를 hvme 작업 폴더(`HVME_HOME`)로 씁니다. `book.yaml`은 지우거나 옮기지 마세요.

## 빠른 시작

Python 3.10 이상이 필요합니다. 책은 Python 3.13.5, macOS(Apple Silicon) CPU에서 점검했습니다.

```bash
git clone https://github.com/no-wave/hvme-causal-ai.git
```

```bash
cd hvme-causal-ai
```

```bash
python3 -m venv .venv
```

```bash
source .venv/bin/activate
```

```bash
pip install -r requirements.txt
```

```bash
jupyter lab
```

Windows에서는 `source .venv/bin/activate` 대신 `.venv\Scripts\activate`를 씁니다. 노트북을 열면 커널이 방금 만든 `.venv`의 Python인지 먼저 확인하세요.

## 노트북 목록

실행 등급은 책의 표기를 따릅니다. **E**는 GPU, API 키, 모델 가중치가 필요 없는 실습입니다. **F**는 Fast 판정 모델이나 Rung 라우터(4B)가, **L**은 인과 언어 모델(4B)이 필요한 실습입니다.

| 장 | 노트북 | 다루는 내용 | 등급 |
|---|---|---|---|
| **1부 hvme 입문** | | | |
| 1 | [01_Setup_And_Environment](01_Setup_And_Environment.ipynb) | 설치 확인, 작업 폴더(HVME_HOME), 환경 변수 | E |
| 2 | [02_Quickstart_With_Ground_Truth](02_Quickstart_With_Ground_Truth.ipynb) | 참값 데모 시나리오로 전 과정 한 번 돌리기 | E |
| 3 | [03_Ladder_Of_Causation](03_Ladder_Of_Causation.ipynb) | 연관·개입·반사실 질문과 엔진 응답 구조 | E |
| **2부 인과 그래프 구축과 검증** | | | |
| 4 | [04_Graph_From_Table](04_Graph_From_Table.ipynb) | PC 알고리즘, 부트스트랩 엣지 빈도, 사전지식 결합 | E |
| 5 | [05_Graph_From_Text](05_Graph_From_Text.ipynb) | 문서의 인과 주장 추출과 문서 간 집계 | E |
| 6 | [06_Graph_Merge](06_Graph_Merge.ipynb) | 별칭 기반 노드 연결과 방향 충돌 해소 | E |
| 7 | [07_Graph_Validation](07_Graph_Validation.ipynb) | 구조 검사(L1), 데이터 반증(L2), 엣지 상태 | E |
| **3부 인과 효과 계산** | | | |
| 8 | [08_Backdoor_Identification](08_Backdoor_Identification.ipynb) | d-분리, 백도어 조정 집합, 식별식 | E |
| 9 | [09_Frontdoor_IV_And_Unidentifiable](09_Frontdoor_IV_And_Unidentifiable.ipynb) | front-door, 도구 변수, 식별 불가 판정 | E |
| 10 | [10_ATE_Estimation](10_ATE_Estimation.ipynb) | 평균 처치 효과, 부트스트랩 구간, 실험 대조(L4) | E |
| 11 | [11_ETT_NDE_NIE](11_ETT_NDE_NIE.ipynb) | 처치군 효과와 자연 직접·간접 효과 | E |
| 12 | [12_PN_PS](12_PN_PS.ipynb) | 필요 확률·충분 확률과 상·하한 | E |
| 13 | [13_Refutation_And_Sensitivity](13_Refutation_And_Sensitivity.ipynb) | 반박 검정과 대안 그래프 민감도(L5) | E |
| **4부 질문에서 답까지** | | | |
| 14 | [14_Ask_End_To_End](14_Ask_End_To_End.ipynb) | `api.ask` 한 번으로 질문에서 답까지 | E |
| 15 | [15_Reading_The_Explanation](15_Reading_The_Explanation.ipynb) | 설명 마크다운, 가정 목록, 수치 검사 | E |
| **5부 hvme 모델 활용** | | | |
| 16 | [16_Fast_Judge](16_Fast_Judge.ipynb) | Fast 모델의 단일 판정과 확신도 문턱 | F |
| 17 | [17_Rung_Router](17_Rung_Router.ipynb) | Rung 라우터 기반 질문 분류 | F·L |
| 18 | [18_Causal_LM_Tool_Loop](18_Causal_LM_Tool_Loop.ipynb) | 인과 LM의 도구 호출 루프(기록 재생) | E |
| 19 | [19_Serving_With_vLLM](19_Serving_With_vLLM.ipynb) | OpenAI 호환 서버 연결(가짜 서버로 실습) | E |
| **6부 에이전트 연동** | | | |
| 20 | [20_MCP_Server](20_MCP_Server.ipynb) | hvme-mcp 서버 등록과 도구 연쇄 호출 | E |
| 21 | [21_Agent_Skills](21_Agent_Skills.ipynb) | 에이전트 스킬 9종과 스킬 흐름 재현 | E |
| **7부 도메인 레시피** | | | |
| 22 | [22_Domain_Marketing](22_Domain_Marketing.ipynb) | 광고비·할인의 효과와 매개 분해 | E |
| 23 | [23_Domain_Manufacturing](23_Domain_Manufacturing.ipynb) | 예방 정비와 불량률, 민감도 부호 반전 | E |
| 24 | [24_Domain_IT_Ops](24_Domain_IT_Ops.ipynb) | 설정 변경과 장애, 근본 원인 후보 비교 | E |
| 25 | [25_Bring_Your_Own_Data](25_Bring_Your_Own_Data.ipynb) | 자체 데이터 변환, HCG 직접 작성, 분석 점검표 | E |
| **부록** | | | |
| A | [A1_Gym_Generate](A1_Gym_Generate.ipynb) | Gym 문항 생성과 정답 재계산 검수 | E |

부록 B(벤치마크 수치 읽는 법)와 부록 C(환경 변수·API·MCP 도구 표)에는 노트북이 없습니다.

## 실행 순서와 주의할 점

**장 순서대로 실행합니다.** 뒤 장의 노트북이 앞 장에서 `work/`에 저장한 그래프를 그래프 ID로 다시 여는 경우가 있습니다. 예를 들어 6장은 4·5장의 그래프를 합칩니다. 처음 실행할 때는 1장부터 차례로 돌리세요.

**모델이 필요한 장(16·17장).** 이 두 장은 Hugging Face의 hvme 모델이 캐시에 받아져 있어야 합니다. 노트북은 `HF_HUB_OFFLINE=1`로 내려받기를 막으므로, 실행하기 전에 모델을 받아 둡니다. 각 모델은 8GB 안팎입니다.

```bash
hf download namuax/hvme-fast-4b
```

```bash
hf download namuax/hvme-router-4b
```

```bash
hf download namuax/hvme-lm-4b
```

16장은 `hvme-fast-4b`, 17장은 `hvme-router-4b`와 `hvme-lm-4b`를 씁니다. 17장은 두 모델을 한 커널에 올리므로 메모리가 17GB쯤 필요합니다. hvme의 기본 LM인 9B 모델(`hvme-lm-9b`)은 이 책에서 쓰지 않습니다. 노트북 첫 셀이 `HVME_LM`을 4B 모델로 지정합니다.

**18장은 기록을 재생합니다.** 인과 LM 4B로 `lm_verify`와 `ask_v1`을 부르면 노트북 CPU에서 한 번에 70분쯤 걸립니다. 그래서 한 번 실행한 기록을 `work/ch18/`에 넣어 두었고, 노트북은 모델을 올리지 않고 이 기록을 읽습니다. `work/ch18/`의 기록 두 개는 지우지 마세요.

**19장은 GPU 서버 없이 돌아갑니다.** vLLM 서버 자리에 localhost의 가짜 OpenAI 호환 서버를 띄워 hvme가 보내는 요청 모양과 호출 경로만 확인합니다. 실제 GPU 서버에 붙이려면 책 19장의 설치·실행 절차를 따르세요.

**21장은 hvme 공개 저장소의 스킬 파일을 읽습니다.** 노트북을 열기 전에 저장소를 `work/hvme-repo`로 얕게 복제해 둡니다. 스킬 파일은 자료로만 읽고, 저장소의 스크립트를 실행하거나 스킬을 설치하지 않습니다.

```bash
git clone --depth 1 https://github.com/namuax/hvme.git work/hvme-repo
```

**외부 LLM API는 부르지 않습니다.** 4·5장의 「외부 LLM」 절은 코드를 보여 주기만 하고 실행하지 않습니다. 문서 추출과 사전지식은 참 그래프를 아는 모의 제공자(`TextOracle`, `NoisyOracle`)로 대신합니다. 그래서 5장의 추출 정확도는 상한치로 읽어야 합니다. `HVME_LLM` 환경 변수가 셸에 남아 있으면 `ask`가 외부 LLM을 부르려 하므로 비워 둡니다.

**책과 같은 수치를 보려면** hvme 버전을 0.1.2로 두고 노트북의 `SEED`를 바꾸지 마세요. 6장과 13장은 집합 순서가 출력에 드러나므로 `PYTHONHASHSEED=0 jupyter lab`으로 띄워야 책의 출력과 같아집니다.

## 실행 시간(맥북 CPU 기준)

| 구분 | 걸리는 시간 |
|---|---|
| 대부분의 E 등급 장 | 장마다 10초~1분 |
| 9·10·11·13·14장 | 장마다 1~4분(부트스트랩과 반복 검정) |
| 16장 | 10분 안쪽(판정 한 번에 10~40초) |
| 17장 | 첫 분류(두 모델 적재 포함) 15~16초, 이후 문항당 16~18초 |

## 관련 링크

- hvme 코드: [github.com/namuax/hvme](https://github.com/namuax/hvme) (Apache 2.0)
- hvme 패키지: [pypi.org/project/hvme](https://pypi.org/project/hvme/)
- 모델 가중치: Hugging Face `namuax/hvme-fast-4b`, `namuax/hvme-router-4b`, `namuax/hvme-lm-4b`

책의 내용이나 실습 코드에 대한 문의와 오류 제보는 이 저장소의 Issues에 남겨 주세요. hvme 자체의 버그는 hvme 저장소에 제보하는 편이 빠릅니다.

## 라이선스

이 저장소의 노트북과 코드는 [Apache License 2.0](LICENSE)으로 배포합니다. 수정, 재배포, 상업적 이용이 허용되며 자세한 조건은 LICENSE 원문을 따릅니다.

Copyright 2026 no-wave

hvme 라이브러리는 별도의 Apache License 2.0 프로젝트이며, Hugging Face의 모델 가중치는 각 모델 카드에 적힌 라이선스를 따릅니다.
