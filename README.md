# AI 기반 제조 데이터분석 입문 · 1일차

두께 데이터로 제품 판정과 공정 변화를 확인한 뒤, 브레이크 패드 마모량을 분석합니다. 실습에서는 코드를 실행하고 결과를 예상해 본 뒤, 직접 작성한 코드의 출력을 해설과 비교합니다.

## 첫 실습 시작

1. 저장소에서 **Code → Download ZIP**을 누르고 압축을 풉니다. 폴더 전체를 JupyterLab 또는 VS Code에서 엽니다.
2. [01. Python으로 합격 판정하기](Practice/01_python_basics.ipynb)를 열고 수업용 Python 커널을 선택합니다. 첫 코드 셀에서 **Shift+Enter**를 누릅니다.
3. 예제 다음의 `TODO` 셀에 코드를 작성합니다. 같은 번호의 [해설 노트북](Solution/01_python_basics_solution.ipynb)을 열면 풀이와 이미 실행된 출력이 보입니다.

## 저장소 구성

| 폴더 | 여기서 할 일 |
| --- | --- |
| [Practice](Practice/) | 예제를 실행하고 TODO 셀 채우기 |
| [Solution](Solution/) | 같은 번호의 예시 코드, 숫자, 표와 그림 확인하기 |
| [data](data/) | 브레이크 패드 분석에 사용할 합성 CSV 열기 |
| [docs](docs/) | Codex 요청 예시, 보고서 양식, 강의 진행표 열기 |
| [codex-run-example](codex-run-example/) | 실제 Codex 프롬프트와 응답, Python 실행값, 검산 과정 보기 |

## 실습 순서

| 실습 | 직접 해볼 일 |
| --- | --- |
| [01. Python 기초](Practice/01_python_basics.ipynb) | 두께를 판정하고 측정 완료 샷의 불량률 계산 |
| [02. NumPy와 Pandas](Practice/02_numpy_pandas.ipynb) | 편차를 계산하고 결측·중복을 확인해 라인별 집계 |
| [03. 시각화와 I-MR 관리도](Practice/03_visualization_spc.ipynb) | 분포를 그리고 감시 구간의 첫 공정 신호 확인 |
| [04. 브레이크 패드 데이터](Practice/04_brake_pad_eda.ipynb) | 데이터 상태 확인, 산점도와 상관계수 계산 |
| [05. OLS 회귀선](Practice/05_brake_pad_ols.ipynb) | Train/Test로 나누고 기울기와 Test 오차 읽기 |
| [06. 잔차 진단](Practice/06_brake_pad_diagnostics.ipynb) | 잔차 그림에서 추가로 점검할 관측 찾기 |
| [07. 마모 한계 도달](Practice/07_brake_pad_intervals.ipynb) | 평균 신뢰구간과 개별 예측구간을 읽고 교점과 외삽 확인 |

각 노트북을 새 커널에서 실행할 수 있습니다. 01–03은 노트북에서 공정용 모의값을 만들고, 04–07은 [합성 CSV](data/brake_pad_wear.csv)의 130행을 사용합니다. 실습을 실행해 생긴 파일은 저장소의 `results/`에서 확인합니다.

## Markdown 문서 써 보기

GitHub에서는 파일을 클릭하면 문서가 읽기 화면으로 열립니다. VS Code에서는 Markdown 파일을 열고 **Ctrl+Shift+V**로 미리 볼 수 있습니다.

| 열 문서 | 언제 열고 어떻게 쓰나요? | 짧은 예시 |
| --- | --- | --- |
| [AGENT_PRACTICE.md](docs/AGENT_PRACTICE.md) | 04–07을 실행한 뒤 공통 조건과 1단계 요청을 Codex에 붙여 넣습니다. | “`data/brake_pad_wear.csv`의 행 수와 결측 수를 확인해 주세요.” 결과의 **130행, 결측 0**을 04 출력과 대조합니다. |
| [REPORT_TEMPLATE.md](docs/REPORT_TEMPLATE.md) | 보고서를 작성할 때 내용을 복사한 뒤 빈칸을 자신의 출력값으로 채웁니다. | “Test RMSE 약 **0.502 mm**, 7.0 mm 평균 교점 약 **38,889 km**. 관측 상한 **29,910 km** 밖의 추정이다.” |
| [INSTRUCTOR.md](docs/INSTRUCTOR.md) | 강의 전 시간표를 잡고 실습 중 주요 숫자를 대조합니다. | 예를 들어 03에 25분을 배정하고, **66번 샷**의 관리도 신호와 제품 규격 충족 여부를 묻습니다. |
| [Solution/README.md](Solution/README.md) | 직접 시도한 번호의 풀이와 출력을 찾습니다. | **01B**를 풀고 01 해설의 `[4, 6]`과 비교합니다. |

[실제 Codex 실행 노트북](codex-run-example/codex_brake_pad_walkthrough.ipynb)에는 프롬프트를 보낸 시점부터 결과를 확인하는 방법까지 저장되어 있습니다.

## 브레이크 패드 입력 데이터

| 열 | 의미 | 관측 범위 |
| --- | --- | --- |
| `mileage_km` | 장착 후 누적 주행거리(km) | 3,406–29,910 |
| `cumulative_wear_mm` | 신품 대비 누적 마모량(mm) | 0.08–6.23 |

이 CSV의 결측과 완전 중복은 각각 0건입니다. **7.0 mm**는 실습에서 정한 마모 한계입니다. 실제 차량에서는 차종·부품별 공식 규격과 실측 두께를 사용합니다.

변수 이름 오류가 나면 위에서부터 실행하세요. CSV 읽기 오류가 나면 저장소 폴더 전체를 열었는지, 모듈 오류가 나면 수업용 Python 커널을 선택했는지 확인하세요.
