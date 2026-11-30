# Codex로 브레이크 패드 분석하기

1. Codex가 처음이라면 [10분 입문 튜토리얼](../docs/CODEX_QUICKSTART.md)의 첫 요청부터 따라 해 보세요.
2. [입문 Jupyter 노트북](1_codex_brake_pad_walkthrough.ipynb)을 열고 위에서부터 **Shift+Enter**로 실행합니다. 합성 CSV를 확인하고, 평균 마모량과 관측 범위 밖 추정의 의미를 살펴봅니다. GitHub 미리보기에서도 실행 결과를 읽을 수 있습니다.
3. 같은 데이터로 직접 요청을 이어가려면 [단계별 Codex 실습](../docs/AGENT_PRACTICE.md)을 엽니다.

## 실제 Codex 실행 기록 · 선택 읽기

브레이크 패드 합성 데이터 분석을 실제로 Codex CLI에 두 번 요청했습니다. 첫 응답에서 받은 코드를 Python으로 실행한 뒤 그 결과를 후속 요청에 넣었습니다. 아래 파일에서 당시 입력과 응답, 실행 결과를 확인할 수 있습니다.

| 파일 | 볼 수 있는 내용 |
| --- | --- |
| [prompt.txt](prompt.txt) | Codex에 전달한 원문 |
| [codex_response.md](codex_response.md) | 첫 Codex 응답과 분석 코드 |
| [run_record.json](run_record.json) | Codex 및 Python 실행 시각, 명령 인자, 종료 코드 |
| [analysis.py](analysis.py) | 첫 Codex 응답에서 저장한 스크립트 |
| [metrics.json](metrics.json) · [regression.png](regression.png) | 실행에서 생성된 수치와 그림 |
| [followup_prompt.txt](followup_prompt.txt) · [followup_response.md](followup_response.md) | 실제 수치를 담은 후속 요청과 Codex의 해석 |
