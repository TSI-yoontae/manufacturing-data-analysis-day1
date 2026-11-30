# Codex 첫 사용 · 10분

주행거리가 긴 구간에서 브레이크 패드의 평균 마모량이 더 클까요? 회색 상자의 요청 두 개로 확인합니다.

## 1. 실습 폴더 열기

ZIP을 풀고 ChatGPT 데스크톱 앱에서 **Codex → 새 채팅**을 엽니다. `README.md`와 `data`가 함께 보이는 폴더를 선택하세요. [공식 시작 안내](https://learn.chatgpt.com/docs/quickstart)

터미널을 쓰는 수업에서는 같은 폴더에서 `codex`를 실행합니다. [CLI 설치 안내](https://learn.chatgpt.com/docs/cli)

## 2. 같은 Codex 채팅에 한 번씩 보내기

**첫 요청 · CSV 확인**

```text
data/brake_pad_wear.csv를 실제로 읽고, 데이터 행 수와 빈칸 수를 알려 주세요.
결과는 채팅에 답하고 파일은 만들거나 수정하지 마세요.
```

확인할 답은 **130행**, **빈칸 0개**입니다. 두 열은 `mileage_km`(km), `cumulative_wear_mm`(mm)입니다.

**후속 요청 · 주행거리별 평균 마모량 비교**

```text
같은 데이터에서 누적 주행거리를 1만 km 미만, 1만 이상~2만 km 미만,
2만 km 이상으로 나눠 주세요. 구간별 관측 수와 평균 마모량(mm, 소수 둘째 자리)을
채팅 표로 보여 주고, 어떤 차이가 보이는지 한 문장으로 설명해 주세요.
```

확인할 값은 **35건 / 1.45 mm**, **60건 / 2.78 mm**, **35건 / 4.46 mm**입니다. 세 구간의 관측 수를 더하면 **130건**입니다.

<details>
<summary>선택 · 산점도로 보기</summary>

```text
가로축을 주행거리(km), 세로축을 마모량(mm)으로 한 산점도를 채팅에 보여 주세요.
```

채팅에 그림이 표시되지 않으면 [산점도 실습](../Practice/4_brake_pad_eda.ipynb)에서 확인하세요.

</details>

## 3. 노트북에서 확인하기

[Codex 첫 노트북](../codex-run-example/1_codex_brake_pad_walkthrough.ipynb)을 JupyterLab 또는 VS Code에서 엽니다. 수업용 Python 커널을 고르고 **Step 1**의 코드 셀을 **Shift+Enter**로 실행해 **130행, 빈칸 0개**를 확인하세요.

<details>
<summary>수업용 Python이 없을 때</summary>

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

노트북 오른쪽 위 **Select Kernel**에서 `.venv`의 Python을 선택하세요.

</details>
