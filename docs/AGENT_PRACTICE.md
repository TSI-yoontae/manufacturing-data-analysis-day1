# Codex 심화 실습 · 브레이크 패드

[첫 실습](CODEX_QUICKSTART.md)과 [브레이크 패드 노트북 4–7](../Practice/)을 마친 뒤 진행하세요. 회색 상자를 하나씩 **같은 Codex 채팅**에 붙여 넣습니다.

## A. 한 단계씩 분석하기

첫 요청에는 공통 조건과 1단계를 함께 보내세요. 각 단계의 숫자와 그림을 실습 노트북과 대조한 뒤 다음 요청을 보냅니다.

**공통 조건**

```text
data/brake_pad_wear.csv는 수업용 합성 데이터입니다. 입력은 읽기 전용으로 사용하세요.
mileage_km은 누적 주행거리(km), cumulative_wear_mm은 누적 마모량(mm)입니다.
원본 행 순서에서 학습 80%, 평가 20%, random_state=1234로 나눠 절편이 있는 OLS를 적용하세요.
마모 한계는 7.0 mm입니다. 결과는 agent-work/step/에 저장하고 확인한 값과 단위를 알려 주세요.
```

**1. 데이터 점검**

```text
행·열 수, 결측, 완전 중복, 음수, 열별 최솟값과 최댓값을 01_data_check.md에 기록해 주세요.
```

**2. 산점도와 상관관계**

```text
산점도를 02_scatter.png에 저장하고 Pearson 상관계수와 관찰한 패턴을 02_correlation.md에 적어 주세요.
```

**3. 회귀와 평가**

```text
학습 데이터로 회귀선을 맞추세요. 학습·평가 행 수, 10,000 km당 마모량,
평가 MAE·RMSE와 평균 기준선의 평가 RMSE를 03_model.md에 적어 주세요.
```

**4. 잔차 진단**

```text
학습 데이터의 잔차-적합값, Q-Q, scale-location, Cook 거리 그림을 04_diagnostics.png에 저장하고
눈에 띄는 패턴을 04_diagnostics.md에 적어 주세요.
```

**5. 구간과 교점**

```text
0–50,000 km에서 평균의 95% 신뢰구간과 개별 관측의 95% 예측구간을 그려 주세요.
예측구간 상한, 평균선, 예측구간 하한이 7.0 mm와 만나는 세 거리를 표시하세요.
그림은 05_threshold.png에, 거리와 관측 범위 밖 여부는 05_threshold.md에 적어 주세요.
```

**6. 재실행과 보고서**

```text
분석 전체를 재실행하는 analysis.py를 작성하고 실행해 주세요.
앞 단계와 결과가 일치하는지 확인하고 docs/REPORT_TEMPLATE.md를 참고해 06_report.md를 작성하세요.
```

수치가 다르면 **입력 파일 → 분할 번호 → 단위** 순서로 확인하세요.

<details>
<summary>B. 선택 실습 · 설계문서로 한 번에 분석하기</summary>

**1. 작업 규칙**

```text
data/brake_pad_wear.csv와 README.md를 읽고 agent-work/one-stop/AGENTS.md를 작성하세요.
입력 읽기 전용, 상대경로, 단위, 재실행과 수치 검수 방법을 명시하세요.
```

**2. 참조와 계획**

```text
위 AGENTS.md를 따르세요. 같은 폴더에 References.md와 Plan.md를 작성해 주세요.
참조 문서에 데이터의 열·범위와 회귀, 잔차, 두 구간, 외삽의 뜻을 적으세요.
계획에는 데이터 점검부터 보고서까지 단계별 입력, 계산, 산출물, 검수 조건을 적으세요.
학습 80%, 평가 20%, random_state=1234와 마모 한계 7.0 mm를 사용하세요.
```

**3. 실행 지시서**

```text
위 문서를 바탕으로 agent-work/one-stop/Task-Prompts.md를 작성하세요.
TASK-ALL과 단계별 과업에 각각 입력, 산출물, 검수 방법을 넣으세요.
analysis.py, figures/, report.md는 agent-work/one-stop/ 아래에 만들도록 지정하세요.
```

**4. 실행과 대조**

```text
Task-Prompts.md의 TASK-ALL을 실행하세요. 보고서는 docs/REPORT_TEMPLATE.md를 따르세요.
구간 그림에 관측 상한과 세 교점을 표시하고, 실행 명령·주요 수치·생성 경로를 알려 주세요.
```

직접 계산, 단계별 요청, 일괄 요청에서 **행 수, 평가 RMSE, 7.0 mm 평균 교점, 외삽 여부**가 일치하는지 확인하세요.

</details>
