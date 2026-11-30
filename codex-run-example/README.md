# 실제 Codex 실행 예제

브레이크 패드 합성 데이터의 분석을 Codex CLI에 두 번 요청했습니다. 첫 응답에서 받은 코드를 Python으로 실행하고, 그 결과를 후속 프롬프트에 넣었습니다. 노트북에 **실제 프롬프트 → 코드 실행 → 그래프와 수치 → Codex 해석 → 독립 검산**이 저장되어 있습니다.

[결과가 저장된 Jupyter 노트북 열기](1_codex_brake_pad_walkthrough.ipynb)

| 파일 | 볼 수 있는 내용 |
| --- | --- |
| [prompt.txt](prompt.txt) | Codex에 전달한 원문 |
| [codex_response.md](codex_response.md) | 첫 Codex 응답과 분석 코드 |
| [run_record.json](run_record.json) | Codex 및 Python 실행 시각, 명령 인자, 종료 코드 |
| [analysis.py](analysis.py) | 첫 Codex 응답에서 저장한 스크립트 |
| [metrics.json](metrics.json) · [regression.png](regression.png) | 실행에서 생성된 수치와 그림 |
| [followup_prompt.txt](followup_prompt.txt) · [followup_response.md](followup_response.md) | 실제 수치를 담은 후속 요청과 Codex의 해석 |

단계별 요청과 일괄 요청은 [Codex 실습 안내](../docs/AGENT_PRACTICE.md)에서 이어갈 수 있습니다.
