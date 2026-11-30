# 실습 해설

노트북의 `TODO` 셀에 코드를 작성한 뒤, 바로 아래 확인 셀을 실행하세요. 여기서는 같은 실습 번호의 예시 코드와 계산 이유를 확인할 수 있습니다.

## 01A. 합격 범위의 양끝 확인하기

```python
edge_results = [spec["lower"] <= value <= spec["upper"] for value in (99.0, 101.0)]
```

두 비교에 모두 등호가 있으므로 99.0과 101.0이 합격합니다.

## 01B. 불합격 샷 번호 모으기

```python
defect_shots = []
for shot, value in enumerate(readings, start=1):
    if judge_thickness(value) == "불합격":
        defect_shots.append(shot)
```

샷 번호를 1부터 매기면 101.2 µm는 4번, 98.8 µm는 6번입니다.

## 01C. 측정이 완료된 샷의 불량률 구하기

```python
measured_count = sum(value is not None for value in readings)
fail_count = sum(judge_thickness(value) == "불합격" for value in readings)
defect_rate_pct = 100 * fail_count / measured_count
```

측정 완료 5개가 분모입니다. 미측정 수량도 함께 보고하면 분모의 근거를 설명할 수 있습니다.

## 02A. 목표와 1 µm 이내인 측정값 고르기

```python
in_tolerance = values[np.abs(deviation) <= 1.0]
```

`np.abs(deviation) <= 1.0`이 참인 위치의 원래 측정값을 꺼냅니다.

## 02B. 불합격 샷을 최근 번호부터 보기

```python
latest_bad_shots = clean.loc[clean["is_defect"], "shot"].sort_values(ascending=False).tolist()
```

분석 대상 `clean`에서 조건을 적용하면 8번 샷이 한 번만 집계됩니다.

## 02C. 판정별 수량을 교차표로 만들기

```python
grade_table = pd.crosstab(clean["line"], clean["in_spec"])
```

B라인은 불합격 2개, 합격 2개입니다. 두 수량을 합하면 B라인의 측정 완료 수량 4개가 됩니다.

## 03A. 규격 이탈 건수 계산하기

```python
spec_fail_count = (~process["in_spec"]).sum()
```

참·거짓을 뒤집어 합하면 제품 규격에서 벗어난 샷 수가 됩니다.

## 03B. 감시 구간의 첫 I 관리도 신호 찾기

```python
first_i_signal = phase_2.loc[i_signal, "shot"].min()
```

관리도 신호와 제품 규격 충족 여부는 각각의 한계값을 사용해 확인합니다.

## 03C. Phase II의 MR 신호 모으기

```python
mr_signal_shots = phase_2.loc[phase_2["moving_range"] > mr_upper, "shot"].tolist()
```

MR이 큰 샷을 찾으면 바로 직전 샷과의 차이를 점검할 수 있습니다.

## 04A. 20,000 km부터의 관측 수 구하기

```python
count_20k = (brake[X_COLUMN] >= 20_000).sum()
```

조건이 참인 위치를 합하면 해당 구간의 행 수가 됩니다.

## 04B. 주행거리가 비슷한 관측들의 마모량 차이 읽기

```python
near_20k = brake.loc[brake[X_COLUMN].between(19_000, 21_000), Y_COLUMN]
wear_spread_mm = near_20k.max() - near_20k.min()
```

높은 양의 상관계수가 있어도 좁은 주행거리 구간에서 마모량에 차이가 보입니다.

## 05A. 5,000 km당 마모 증가량으로 바꾸기

```python
extra_wear_5000 = 5_000 * slope
```

기울기의 단위는 mm/km입니다. 거리를 곱하면 마모량 변화의 단위는 mm가 됩니다.

## 05B. MAE를 직접 계산해 보기

```python
test_errors = y_test - test_predictions
mae_from_errors = test_errors.abs().mean()
```

양수와 음수가 서로 상쇄되지 않도록 각 오차에 먼저 절댓값을 적용합니다.

## 06A. 학생화 잔차가 큰 행 번호 찾기

```python
unusual_rows = sorted(studentized[studentized.abs() > 2].index.tolist())
```

절댓값이 큰 행은 실제 마모와 회귀선의 차이가 큰 점검 후보입니다.

## 06B. 회귀선에 가장 영향이 큰 행 찾기

```python
highest_cook_row = cook_distance.idxmax()
```

Cook 거리는 한 행이 회귀선에 미치는 영향의 크기를 나타냅니다. 관측값의 기록과 조건부터 확인합니다.

## 07A. 20,000 km에서 두 구간 폭 비교하기

```python
row = at_20k.iloc[0]
widths_at_20k = (
    row["mean_ci_upper"] - row["mean_ci_lower"],
    row["obs_ci_upper"] - row["obs_ci_lower"],
)
```

이 거리에서 개별 관측의 산포를 포함하는 예측구간이 평균 신뢰구간보다 넓습니다.

## 07B. 실습 한계를 6.5 mm로 바꿔 보기

```python
distance_at_65 = (6.5 - intercept) / slope
```

한계를 0.5 mm 낮추면 평균선의 도달 거리는 짧아집니다. 짧아진 값도 관측 상한과 대조합니다.
