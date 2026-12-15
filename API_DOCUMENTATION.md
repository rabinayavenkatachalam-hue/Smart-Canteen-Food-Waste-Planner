# Smart Canteen Food Waste Planner — REST API Documentation

Base URL (local development): `http://127.0.0.1:8000`
Interactive Swagger UI: `http://127.0.0.1:8000/docs`

---

## 1. Authentication & Settings
- `POST /api/auth/login` — Authenticate manager (`username`, `password`), returns signed bearer token and user profile.
- `GET /api/auth/me` — Verify active bearer token and return manager profile.
- `POST /api/auth/change-password` — Update manager password (`current_password`, `new_password`) using salted PBKDF2-HMAC-SHA256.
- `GET /api/auth/settings` — Retrieve default cost assumptions (`shortage_penalty_per_unit`, `active_ml_model`) and recent `experiment_logs`.
- `PUT /api/auth/settings` — Persist default cost assumptions and active ML model into SQLite `cost_assumptions`.

## 2. Dashboard
- `GET /api/dashboard/overview` — Returns KPIs (`total_prepared`, `total_sold`, `total_leftover`, `waste_percentage`, `estimated_waste_cost`, `most_wasted_item`, `predicted_next_day_demand`), daily & weekly series, item rankings, and recent service records.

## 3. Food Inventory & Daily Sales Records
- `GET /api/inventory/items` — List all menu items joined with `inventory` stock levels.
- `POST /api/inventory/items` — Add a new food item and initialize its `inventory` record.
- `PUT /api/inventory/items/{item_id}` — Update item pricing, cost, shelf life, or inventory cap.
- `POST /api/inventory/items/{item_id}/adjust-stock` — Adjust current stock by `delta_units`.
- `DELETE /api/inventory/items/{item_id}` — Remove food item and cascaded inventory/sales rows.
- `GET /api/inventory/logs` — List daily sales records with optional filters (`meal_slot`, `item_id`, `stockout_only`).
- `POST /api/inventory/logs` — Create or update a daily sales record with strict FR-01 reconciliation (`Prepared = Sold + Leftover + Other Disposal`), closure-day support, and stock-out censoring detection.
- `DELETE /api/inventory/logs/{log_id}` — Delete a daily sales record.

## 4. Data Processing & CSV Management
- `GET /api/datasets/status` — Active dataset summary, EDA statistics, upload/cleaning history logs, and sample rows.
- `POST /api/datasets/inspect` — Dry-run CSV validation (schema, missing values, duplicates, negative values, FR-01 mismatches, stock-out censoring, EDA stats).
- `POST /api/datasets/upload` — Archive raw CSV to `data/raw_uploads/`, import cleaned rows into SQLite, and automatically retrain all 3 ML models.
- `POST /api/datasets/reset-synthetic` — Restore the built-in 6-week synthetic sample dataset and retrain models.
- `GET /api/datasets/download-cleaned` — Download cleaned dataset CSV.
- `GET /api/datasets/download-sample` — Download synthetic sample CSV.

## 5. ML Demand Prediction
- `GET /api/forecasting/summary` — Returns chronological evaluation metrics (MAE, RMSE) for **Moving Average Baseline**, **Random Forest Regressor**, and **Gradient Boosting Regressor**, per-item censoring audit, test-set actual vs predicted series, and next-day forecasts.
- `POST /api/forecasting/retrain` — Retrain all models, persist Joblib bundle to `ml/artifacts/demand_models_bundle.joblib`, and record an entry in `experiment_logs`.

## 6. Preparation Recommendations
- `GET /api/recommendations` — Generate Newsvendor preparation recommendations for `plan_date`, `event_flag`, `shortage_penalty_per_unit`, and `model_choice`, including `recommendation_explanation`, shelf-life advisories, and inventory caps.
- `POST /api/recommendations/override` — Save manager override quantity & reason into `manager_overrides`.
- `DELETE /api/recommendations/override` — Clear manager override.

## 7. Food Waste Analytics
- `GET /api/analytics/waste` — Returns waste totals, waste %, estimated waste cost, stock-out frequency, most wasted items, daily/weekly trends, and meal-slot/day-type breakdowns (filterable by `meal_slot` and `day_type`).

## 8. Cost Comparison Simulator
- `GET /api/simulation` — Compare preparation policies (Fixed Historical Average, Moving Average, ML-Based Forecasting, Manager-Adjusted) on both the identical holdout test split and configurable forward horizon.
- `POST /api/simulation/run` — Run simulation with custom `unit_cost_overrides`, `custom_prep_quantities`, `shortage_penalty_per_unit`, and `horizon_days`.

## 9. Reports & Exports
- `GET /api/reports` — Retrieve tabular preview payloads for all report categories.
- `GET /api/reports/download?report_type=...` — Download CSV for `inventory`, `daily_sales`, `daily_waste`, `demand_predictions`, `preparation_recommendations`, `cost_comparison`, or `ml_evaluation` (also saved to `reports/`).
