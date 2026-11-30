# 처음 쓰는 Codex · 브레이크 패드 데이터로 10분 실습

**오늘 할 일**은 브레이크 패드 합성 CSV를 열어 행 수와 빈칸을 확인하고, 그 결과를 짧은 메모로 저장하는 것입니다. Python 문법을 몰라도 시작할 수 있습니다.

Codex는 선택한 폴더의 파일을 읽고, 요청에 따라 코드나 문서를 만들고 실행하는 도구입니다. **프롬프트**는 Codex 채팅에 보내는 요청 문장입니다.

## 0. Codex에서 실습 폴더 열기

1. GitHub에서 **Code → Download ZIP**을 누르고 압축을 풉니다. 이미 실습 폴더가 있다면 그 폴더를 사용하세요.
2. ChatGPT 데스크톱 앱에 로그인하고 상단 제품 메뉴에서 **Codex**를 선택합니다. 새 채팅을 열고 작업할 로컬 폴더를 선택합니다. `README.md`, `data`, `Practice`가 함께 보이는 폴더가 맞습니다.
3. 아래 `text` 상자에 있는 문장을 **Codex 채팅**에 한 개씩 붙여 넣고 전송합니다.

수업에서 터미널용 Codex(CLI)를 쓰는 경우에는 [공식 CLI 설치 안내](https://learn.chatgpt.com/docs/cli)에 따라 설치합니다. VS Code에서 같은 실습 폴더를 연 뒤 **Terminal → New Terminal**에서 `codex`를 실행하고 로그인합니다. 아래 요청은 `codex`가 시작된 뒤 뜨는 입력창에 붙여 넣습니다.

[OpenAI 공식 데스크톱 시작 안내](https://learn.chatgpt.com/docs/quickstart)

## 1. 첫 요청 · CSV 읽기

먼저 파일을 찾아 읽는 작업만 요청합니다. `data/brake_pad_wear.csv`는 실습 폴더의 `data` 안에 있는 파일입니다.

```text
data/brake_pad_wear.csv를 열고 데이터 행 수, 열 이름, 빈칸의 총개수를 알려 주세요.
맨 위 한 줄의 열 이름은 데이터 행에서 빼 주세요.
어떻게 확인했는지 한 문장으로 설명하고, 파일은 수정하지 마세요.
```

**기대 결과**는 데이터 **130행**, 열 이름 **`mileage_km`**와 **`cumulative_wear_mm`**, 빈칸 **0개**입니다. 각각 누적 주행거리(km)와 누적 마모량(mm)입니다. [입력 CSV](../data/brake_pad_wear.csv)의 제목 줄로 열 이름을 확인하고, 노트북의 첫 단계에서 행 수와 빈칸을 다시 계산해 보세요. Codex의 설명 문구는 실행마다 달라질 수 있습니다.

## 2. 같은 채팅에서 결과 저장하기

이번에는 확인한 숫자를 한 파일에 기록하도록 요청합니다. 원하는 **파일 경로**와 **내용**을 함께 적으면 결과를 찾고 확인하기 쉽습니다.

```text
방금 확인한 결과를 agent-work/first-codex/summary.md에 저장해 주세요.
행 수, 열 이름과 단위, 빈칸 수를 각각 한 줄로 적어 주세요.
이 파일만 작성하고, 저장한 경로를 알려 주세요.
```

실습 폴더에서 `agent-work → first-codex → summary.md`를 열어 **130행, 두 열과 단위, 빈칸 0개**가 적혀 있는지 확인합니다. Codex 화면에 변경 파일 목록이 표시되면 그 목록에서도 파일을 열 수 있습니다. 문장이 어색하거나 단위가 빠졌다면 같은 채팅에서 “`summary.md`의 거리 단위를 km, 마모량 단위를 mm로 써 주세요.”처럼 수정할 부분만 짚으세요.

## 3. Jupyter 노트북에서 결과 확인하기

1. VS Code의 **File → Open Folder**에서 실습 폴더를 엽니다. [VS Code의 Jupyter 설정 안내](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)에 따라 Python과 Jupyter 확장을 준비한 뒤 [입문 노트북](../codex-run-example/1_codex_brake_pad_walkthrough.ipynb)을 엽니다.
2. 오른쪽 위 **Select Kernel**에서 수업용 Python을 선택합니다. **셀**은 설명이나 코드가 들어 있는 칸입니다. 첫 코드 셀을 클릭하고 **Shift+Enter**를 눌러 바로 아래에 나온 숫자를 메모와 대조합니다.
3. 나머지 코드 셀도 위에서부터 실행하세요. 그래프에서 점은 관측값, 선은 모형이 추정한 평균 마모량입니다.

수업용 Python이 없다면 실습 폴더의 터미널에서 Windows는 `py --version`, macOS와 Linux는 `python3 --version`으로 버전을 확인합니다. 3.10 미만이거나 명령을 찾을 수 없으면 Python 3.10 이상을 설치한 뒤, 아래 명령을 위에서부터 한 줄씩 실행합니다. VS Code에서 이때 만든 `.venv`의 Python을 커널로 선택하세요.

**Windows**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

이미 JupyterLab을 사용 중이면 실습 폴더에서 JupyterLab을 열고, 왼쪽 파일 목록에서 같은 노트북을 선택해도 됩니다. 실행 환경을 준비하기 전에는 GitHub의 노트북 미리보기에서 저장된 출력을 읽을 수 있습니다.

| 화면에 보이는 문제 | 먼저 확인할 것 |
| --- | --- |
| Codex가 CSV를 찾지 못함 | 선택한 폴더에 `data/brake_pad_wear.csv`가 있는지 확인합니다. ZIP 안을 보고 있다면 먼저 압축을 풉니다. |
| Codex가 메모 내용만 답하고 파일이 없음 | 같은 채팅에서 “실습 폴더에 `agent-work/first-codex/summary.md` 파일을 실제로 저장해 주세요.”라고 요청합니다. |
| `ModuleNotFoundError` | 패키지를 설치한 Python과 노트북 오른쪽 위에 표시된 커널이 같은 환경인지 확인합니다. |
| `NameError` 또는 예전 출력이 보임 | 커널을 다시 시작하고 맨 위 코드 셀부터 순서대로 실행합니다. |

여기까지 했다면 **파일을 지정해 요청하고 → 결과를 저장하고 → 숫자를 검산**한 것입니다. 다음에는 [한 단계씩 요청하는 심화 실습](AGENT_PRACTICE.md)에서 산점도, 회귀, 오차를 같은 방식으로 확인합니다.
