현재 환경은 읽기 전용이고, 실행 정책이 `brake_pad_wear.csv`를 읽는 PowerShell 명령도 차단했습니다. 따라서 CSV의 실제 수치와 교점의 외삽 여부를 확인하지 못했습니다. `analysis.py`, `metrics.json`, `regression.png`는 생성되지 않았으며, 요청하신 Python 명령도 실행되지 않았습니다.

아래는 `analysis.py`로 저장해 실행할 수 있는 스크립트입니다. `missing_values`는 두 열의 결측 셀 합계이고, `duplicate_rows`는 완전히 같은 행이 처음 나타난 뒤 반복된 횟수입니다. 데이터 품질 지표는 원본 전체에서 계산하며, 회귀에는 CSV의 행 순서를 유지한 상태에서 지정된 `train_test_split`을 적용합니다.

```python
import argparse
import json
from pathlib import Path

import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, mean_squared_error
from sklearn.model_selection import train_test_split


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--input", type=Path, required=True)
    parser.add_argument("--output-dir", type=Path, required=True)
    args = parser.parse_args()

    data = pd.read_csv(args.input)
    mileage = data["mileage_km"]
    wear = data["cumulative_wear_mm"]
    minimum = float(mileage.min())
    maximum = float(mileage.max())
    missing = int(data.isna().sum().sum())
    if missing:
        raise ValueError(f"CSV contains {missing} missing values.")

    random_state = 1234
    x_train, x_test, y_train, y_test = train_test_split(
        mileage.to_numpy().reshape(-1, 1),
        wear.to_numpy(),
        test_size=0.20,
        random_state=random_state,
    )
    model = LinearRegression(fit_intercept=True).fit(x_train, y_train)
    predicted = model.predict(x_test)
    baseline = np.full(y_test.shape, y_train.mean())
    intercept = float(model.intercept_)
    slope = float(model.coef_[0])
    threshold = 7.0
    if slope == 0:
        raise ValueError("A horizontal mean regression line has no unique intersection.")
    intersection = (threshold - intercept) / slope

    metrics = {
        "data_rows": len(data),
        "data_columns": data.shape[1],
        "missing_values": missing,
        "duplicate_rows": int(data.duplicated().sum()),
        "observed_mileage_min_km": minimum,
        "observed_mileage_max_km": maximum,
        "pearson_r": float(mileage.corr(wear, method="pearson")),
        "train_rows": len(y_train),
        "test_rows": len(y_test),
        "random_state": random_state,
        "intercept_mm": intercept,
        "slope_mm_per_km": slope,
        "wear_per_10000_km_mm": slope * 10_000,
        "train_r2": float(model.score(x_train, y_train)),
        "test_mae_mm": float(mean_absolute_error(y_test, predicted)),
        "test_rmse_mm": float(np.sqrt(mean_squared_error(y_test, predicted))),
        "test_baseline_rmse_mm": float(np.sqrt(mean_squared_error(y_test, baseline))),
        "threshold_mm": threshold,
        "mean_threshold_km": intersection,
        "mean_threshold_is_extrapolation": not minimum <= intersection <= maximum,
    }

    output_dir = args.output_dir
    output_dir.mkdir(parents=True, exist_ok=True)
    fig, ax = plt.subplots(figsize=(9, 5), layout="constrained")
    ax.scatter(mileage, wear, s=20, alpha=0.55, label="Observed wear (mm)")
    ax.plot(
        [minimum, maximum],
        model.predict(np.array([[minimum], [maximum]])),
        color="tab:orange",
        label="Mean fitted wear (mm)",
    )
    if metrics["mean_threshold_is_extrapolation"]:
        boundary = minimum if intersection < minimum else maximum
        ax.plot(
            [boundary, intersection],
            [intercept + slope * boundary, threshold],
            linestyle="--",
            color="tab:orange",
            label="Extrapolated mean wear (mm)",
        )
    ax.axhline(threshold, color="tab:red", linestyle=":", label="Limit (7.0 mm)")
    ax.axvline(
        maximum, color="0.4", linestyle="-.",
        label=f"Observed max ({maximum:,.0f} km)",
    )
    ax.scatter(
        [intersection], [threshold], color="black", zorder=5,
        label=f"Mean intersection ({intersection:,.0f} km)",
    )
    ax.set(xlabel="Mileage (km)", ylabel="Cumulative wear (mm)")
    ax.legend()
    fig.savefig(output_dir / "regression.png", dpi=180)
    plt.close(fig)

    (output_dir / "metrics.json").write_text(
        json.dumps(metrics, indent=2, allow_nan=False) + "\n",
        encoding="utf-8",
    )
    print(json.dumps(metrics, indent=2, allow_nan=False))


if __name__ == "__main__":
    main()
```

실행 명령은 다음과 같습니다.

```powershell
python analysis.py --input brake_pad_wear.csv --output-dir .
```

실행 결과에서 `test_rmse_mm`이 `test_baseline_rmse_mm`보다 작으면, 주행거리를 사용한 회귀가 Train 평균만 예측한 기준선보다 Test에서 오차가 작았다는 뜻입니다. `mean_threshold_km`이 `observed_mileage_max_km`보다 크면, 평균 회귀선이 7.0 mm에 도달하는 지점은 관측 상한 너머의 외삽입니다. 7.0 mm는 수업에서 정한 가상의 한계이며, 이 해석은 해당 합성 데이터에 한정됩니다.