# Codex로 브레이크 패드 데이터 분석하기 · 25–30분

주행거리가 긴 구간에서 평균 마모량이 더 클까요? **먼저 예상하고, 같은 채팅에서 계산하고, 구간을 바꿔 결론을 다시 확인합니다.** 수업용 합성 CSV 하나를 사용합니다.

## 준비 · 3분

ZIP을 풀고 ChatGPT 데스크톱 앱에서 **Codex → 새 채팅**을 엽니다. `README.md`와 `data`가 함께 보이는 폴더를 선택하세요. 터미널을 쓰는 수업에서는 같은 폴더에서 `codex`를 실행합니다. [데스크톱 시작 안내](https://learn.chatgpt.com/docs/quickstart) · [CLI 설치 안내](https://learn.chatgpt.com/docs/cli)

아래 회색 상자는 **같은 Codex 채팅에 하나씩** 보냅니다. 답은 채팅에서 확인합니다.

## Step 1. 어떤 데이터인지 확인하기 · 5분

첫 요청으로 행 수, 두 열의 뜻과 관측 범위를 확인합니다. 어느 거리 구간에서 마모량이 가장 클지 먼저 예상해 보세요.

```text
data/brake_pad_wear.csv를 직접 읽어 주세요. 데이터 행 수, 빈칸 수, 완전 중복 행 수를 세어 주세요.
mileage_km(주행거리)과 cumulative_wear_mm(누적 마모량)의 최솟값과 최댓값을 단위와 함께 채팅에 알려 주세요.
파일은 만들거나 수정하지 마세요.
```

**확인할 것** · Codex가 사용한 파일과 단위가 맞는지 확인합니다. [노트북](../codex-run-example/1_codex_brake_pad_walkthrough.ipynb) Step 1에서도 행 수와 빈칸 수를 검산할 수 있습니다.

## Step 2. 주행거리별 평균 비교하기 · 6분

세 구간을 비교합니다. 한 구간에 속한 CSV 행 하나를 관측 한 건으로 셉니다.

```text
같은 CSV에서 주행거리를 10,000 km 미만, 10,000 이상 20,000 km 미만, 20,000 km 이상으로 나눠 주세요.
구간별 관측 수와 평균 마모량(mm, 소수 둘째 자리)을 채팅 표로 보여 주고, 관측 수의 합도 알려 주세요.
가장 낮은 평균과 가장 높은 평균을 숫자로 비교해 주세요.
```

**확인할 것** · 세 구간의 관측 수를 더하고 Step 1의 전체 행 수와 같은지 확인합니다. 가장 높은 평균이 처음 예상과 일치했나요?

## Step 3. 구간 경계를 바꿔 다시 비교하기 · 6분

20,000 km 기준을 22,000 km로 옮겨 봅니다. 답을 받기 전에 어느 구간의 관측 수가 그대로일지 예상하세요. 아래 요청의 대괄호에는 자신이 확인하고 싶은 변화를 넣습니다.

```text
두 번째 경계만 20,000 km에서 22,000 km로 바꿔 같은 표를 다시 계산해 주세요.
세 구간의 관측 수와 평균 마모량을 이전 표와 비교해 주세요.
[내가 특히 확인하고 싶은 변화]를 채팅에서 짚어 주세요.
```

예를 들어 대괄호에 “가운데 구간의 관측 수가 몇 건 늘었는지”를 넣으세요. [노트북](../codex-run-example/1_codex_brake_pad_walkthrough.ipynb) Step 2에서 경곗값을 바꿔 직접 검산할 수 있습니다.

## Step 4. 데이터가 보여 주는 패턴 설명하기 · 6분

```text
구간으로 나누기 전 전체 데이터에서 주행거리와 마모량의 피어슨 상관계수 r을 계산해 주세요.
구간별 평균과 상관계수에서 읽을 수 있는 패턴 한 가지와,
이 두 열만으로는 답할 수 없는 질문 한 가지를 채팅에 적어 주세요.
가능하면 채팅에서 산점도도 보여 주세요. 가로축은 주행거리(km), 세로축은 마모량(mm)입니다.
```

**마무리** · 어느 기준에서도 평균이 어떻게 달라졌는지, 근거 숫자 두 개를 넣어 짝에게 설명합니다. 그림이 채팅에 표시되지 않으면 [산점도 실습](../Practice/4_brake_pad_eda.ipynb)에서 확인하세요.

<details>
<summary>직접 해본 뒤 결과 확인하기</summary>

- **Step 1** · 130행, 빈칸 0개, 완전 중복 0행. 주행거리 3,406–29,910 km, 마모량 0.08–6.23 mm.
- **Step 2** · 구간별 관측 수와 평균은 **35건 · 1.45 mm**, **60건 · 2.78 mm**, **35건 · 4.46 mm**입니다.
- **Step 3** · 기준을 바꾸면 **35건 · 1.45 mm**, **71건 · 2.96 mm**, **24건 · 4.70 mm**입니다. 가운데 구간으로 11건이 옮겨가고, 합계는 그대로 130건입니다.
- **Step 4** · 상관계수는 약 **0.933**입니다. 두 가지 기준 모두 긴 거리 구간에서 평균 마모량이 더 컸습니다. 같은 거리를 달려도 운전 조건에 따라 마모량이 달라지는지는 이 CSV에 운전 조건이 없어 확인할 수 없습니다.

</details>

다음에는 [Codex 회귀 실습](AGENT_PRACTICE.md)에서 예측 오차와 마모 한계 도달 거리를 비교해 보세요.

<details>
<summary>노트북 실행에 필요한 Python 설정</summary>

Python 3.10 이상과 [VS Code의 Python·Jupyter 확장](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)을 준비합니다. 실습 폴더의 터미널에서 운영체제에 맞는 두 줄을 실행하세요.

**Windows**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS·Linux**

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

[노트북](../codex-run-example/1_codex_brake_pad_walkthrough.ipynb)을 열고 오른쪽 위 **Select Kernel**에서 `.venv`의 Python을 선택합니다. 첫 코드 셀부터 **Shift+Enter**로 실행하세요.

</details>
