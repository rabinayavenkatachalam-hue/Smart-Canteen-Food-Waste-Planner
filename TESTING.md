# Testing & Acceptance Verification Guide

This document describes how the functional requirements (**FR-01`–`FR-05**) and acceptance tests (**AT-01`–`AT-03**) are implemented and verified in `Smart Canteen Food Waste Planner`.

---

## Automated Test Suite

Run all automated tests via Pytest:

```powershell
cd smart-canteen-food-waste-planner\backend
.\.venv\Scripts\pytest.exe tests\test_acceptance.py -v
```

---

## Functional Requirements Coverage

| ID | Requirement | Implementation & Verification |
|---|---|---|
| **FR-01** | Prepared = Sold + Leftover when no other disposal is recorded | Enforced in [`ServiceLogCreate`](backend/app/schemas.py) (`422` HTTP error on mismatch), [`inspect_and_clean_csv`](backend/app/data_quality.py), and live validation banner in Inventory UI. Tested by `test_fr01_balance_validation_rejects_mismatch` and `test_fr01_balance_validation_accepts_valid_entry`. |
| **FR-02** | Seasonal/rolling baseline & candidate demand model | Implemented in [`ml_pipeline.py`](backend/app/ml_pipeline.py): lagged 7d + same-weekday rolling baseline vs `RandomForestRegressor` evaluated on chronological train/test split with MAE & RMSE. |
| **FR-03** | Safe preparation quantity rules & stock-out censoring | Implemented in [`ml_pipeline.py`](backend/app/ml_pipeline.py) and [`planner.py`](backend/app/planner.py). Detects `leftover_units == 0` stock-outs, caps recommendations at `available_inventory_units`, surfaces shelf-life batching notes, and never auto-approves food safety decisions. |
| **FR-04** | Simulate waste cost and lost-sales cost under 3 policies | Implemented in [`simulate_policies`](backend/app/planner.py) comparing Historical Baseline, Demand Forecast-Based, and Manager-Adjusted policies over configurable horizons. |
| **FR-05** | Per-item uncertainty & manager override functionality | Ensemble tree 80% intervals + standard deviation surfaced in Forecasting & Prep Recommendations pages; overrides persisted in SQLite `preparation_overrides` via `/api/recommendations/override`. |

---

## Acceptance Test Cases

### AT-01: Stock-Out Censoring Protection
- **Scenario**: A popular food item (e.g., `Dosa` or `Idly`) sells out (`leftover_units == 0`, `units_sold == units_prepared`).
- **Expected Behavior**: The system detects `is_censored = 1`, records that observed sales represent only a right-censored lower bound (`true_demand >= units_sold`), applies conservative lower-bound handling + sample weighting instead of equating `units_sold` to true unconstrained demand, widens uncertainty intervals, and excludes censored test rows from point-error MAE while documenting them explicitly.
- **Automated Test**: `test_at01_stockout_censoring_not_equated_to_unconstrained_demand`.

### AT-02: Planned Event Cancellation Response
- **Scenario**: A planned campus event (`event_flag = 1`) is cancelled (`event_flag = 0`).
- **Expected Behavior**: Toggling `event_flag` from `1` to `0` on the Prep Recommendations or Cost Simulation page immediately triggers fresh Random Forest predictions and reduces recommended preparation quantities across items.
- **Automated Test**: `test_at02_event_cancellation_updates_recommendations`.

### AT-03: Shortage Penalty Sensitivity Trade-off
- **Scenario**: A mentor changes the shortage penalty assumption (e.g., from `₹5/unit` to `₹80/unit`).
- **Expected Behavior**: Increasing shortage penalty increases the Newsvendor critical fractile `q*`, raising recommended preparation quantities, lowering expected shortage units/lost-sales exposure, and increasing expected leftover/waste cost — visibly reflected across cards and the sensitivity trade-off chart.
- **Automated Test**: `test_at03_shortage_penalty_changes_quantity_and_cost_tradeoff`.
