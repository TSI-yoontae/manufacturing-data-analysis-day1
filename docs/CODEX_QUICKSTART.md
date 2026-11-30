# Codex 첫 사용 · 10분

브레이크 패드 실습 CSV의 행과 빈칸을 세고, 결과를 메모로 저장합니다.

## 1. 실습 폴더 열기

ZIP을 풀고 ChatGPT 데스크톱 앱에서 **Codex → 새 채팅**을 엽니다. `README.md`와 `data`가 함께 보이는 폴더를 선택하세요. [공식 시작 안내](https://learn.chatgpt.com/docs/quickstart)

터미널을 쓰는 수업에서는 같은 폴더에서 `codex`를 실행합니다. [CLI 설치 안내](https://learn.chatgpt.com/docs/cli)

## 2. 회색 상자를 하나씩 Codex 채팅에 붙여 넣기

**첫 요청 · CSV 확인**

```text
data/brake_pad_wear.csv를 읽어 주세요. 제목 줄을 뺀 데이터 행 수,
두 열의 이름과 단위, 빈칸 수를 알려 주세요. 파일은 수정하지 마세요.
```

확인할 답은 **130행**, **빈칸 0개**입니다. 두 열은 `mileage_km`(km), `cumulative_wear_mm`(mm)입니다.

**후속 요청 · 메모 저장**

```text
방금 확인한 행 수, 열 이름과 단위, 빈칸 수를
agent-work/first-codex/summary.md에 저장해 주세요.
이 파일만 작성하고 저장한 경로를 알려 주세요.
```

실습 폴더에서 `agent-work/first-codex/summary.md`를 열어 숫자를 확인합니다.

## 3. 노트북에서 확인하기

[Codex 첫 노트북](../codex-run-example/1_codex_brake_pad_walkthrough.ipynb)을 JupyterLab 또는 VS Code에서 엽니다. 수업용 Python 커널을 고르고 첫 코드 셀에서 **Shift+Enter**를 눌러 **130행, 빈칸 0개**가 나오는지 확인하세요.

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
