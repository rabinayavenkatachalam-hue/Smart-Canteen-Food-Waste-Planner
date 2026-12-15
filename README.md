# Smart Canteen Food Waste Planner

A full-stack machine learning and decision-support web application designed for college canteens to forecast daily food demand, prevent early stock-outs, reduce food waste, and simulate preparation cost trade-offs.

---

## Key Capabilities

1. **Overview Dashboard**: Live KPIs (Total Prepared, Total Sold, Leftover, Waste %, Predicted Next-Day Demand, Estimated Waste Cost, Estimated Lost-Sales Cost), 21-day sales/waste trend charts, popular items ranking, and recent activity feed.
2. **Food Inventory Management**: Full CRUD for menu items (price, unit cost, shelf-life hours, available inventory capacity, food safety guidance) and daily service logging with **FR-01 quantity balance validation** (`Prepared = Sold + Leftover` when no other disposal is recorded).
3. **Dataset Management**: CSV upload, schema validation (`service_date, meal_slot, item_id, units_prepared, units_sold, leftover_units, price_band, event_flag, day_type`), missing-value & duplicate detection, FR-01 row balance audit, stock-out censoring detection, cleaned CSV export, and one-click reset to the synthetic demo dataset.
4. **Demand Forecasting (Scikit-learn)**:
   - Leak-free chronological feature engineering (lagged 7d/14d rolling averages, same-weekday rolling averages, day-of-week, meal slot, price band, campus event flag).
   - Compares **Historical Rolling Baseline** vs **Random Forest Regressor** on a strict **chronological train/test split** (MAE & RMSE) with **80% ensemble prediction intervals**.
   - **Stock-out Censoring Handling (AT-01)**: Never treats observed sales as unconstrained demand when an item sells out (`leftover_units == 0`). Flags censored rows as lower bounds and warns when uncensored history is insufficient.
5. **Food Preparation Recommendations**: Critical-fractile (Newsvendor) preparation recommendations balancing waste cost vs shortage penalty, respecting shelf-life, available inventory caps, food safety advisories (human verification always required), event toggles (**AT-02**), and manager manual overrides.
6. **Cost Simulation**: Compares 3 policies over configurable horizons (`1d`, `7d`, `14d`, `30d`) and shortage penalties (**AT-03**):
   - *Historical Baseline Policy*
   - *Demand Forecast-Based Policy*
   - *Manager-Adjusted Policy*
7. **Reports & CSV Exports**: Daily waste, weekly sales, food-wise demand, model prediction performance, and policy cost comparison tables/charts with downloadable CSV exports.

---

## Technology Stack

- **Frontend**: React.js (Vite), Tailwind CSS, Recharts, Lucide Icons
- **Backend**: Python FastAPI, Uvicorn, Pydantic
- **ML & Data**: Scikit-learn, Pandas, NumPy, Joblib
- **Database**: SQLite (`backend/data/canteen.db`)
- **Sample Data**: 6-week synthetic dataset (`backend/data/sample_canteen_data.csv`, clearly labeled as synthetic demo data)

---

## Project Structure

```
smart-canteen-food-waste-planner/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI entry point & startup seeding/training
│   │   ├── database.py          # SQLite schema & connection helpers
│   │   ├── schemas.py           # Pydantic models + FR-01 balance check
│   │   ├── data_generator.py    # 6-week synthetic dataset generator (Idly, Dosa, Rice, Chapati, Pongal, Poori)
│   │   ├── data_quality.py      # CSV validator, duplicate/missing detector, cleaning pipeline
│   │   ├── ml_pipeline.py       # Feature engineering, rolling baseline, Random Forest, censoring handling
│   │   ├── planner.py           # Newsvendor recommendations & 3-policy cost simulator
│   │   └── routers/             # API endpoints for all 7 pages
│   ├── data/
│   │   ├── canteen.db           # Auto-created SQLite database
│   │   └── sample_canteen_data.csv
│   ├── models/
│   │   └── demand_rf_bundle.joblib
│   ├── tests/
│   │   └── test_acceptance.py   # Pytest suite (FR-01..FR-05 & AT-01..AT-03)
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/client.js
│   │   ├── components/
│   │   └── pages/               # 7 dashboard pages
│   └── package.json
├── README.md
└── TESTING.md
```

---

## Setup & Execution Instructions

### 1. Backend Setup (FastAPI + ML Pipeline)

```powershell
cd smart-canteen-food-waste-planner\backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

On first startup, the backend automatically:
1. Initializes `backend/data/canteen.db` (SQLite).
2. Seeds the 6 food items (`Idly`, `Dosa`, `Rice`, `Chapati`, `Pongal`, `Poori`) and 42 days of clearly labeled synthetic demo records (`backend/data/sample_canteen_data.csv`).
3. Trains and persists the Random Forest model bundle (`backend/models/demand_rf_bundle.joblib`).

API docs are available at `http://127.0.0.1:8000/docs`.

### 2. Frontend Setup (React + Tailwind + Recharts)

```powershell
cd smart-canteen-food-waste-planner\frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser. Vite proxies `/api/*` requests directly to `http://127.0.0.1:8000`.

### 3. Run Automated Acceptance Tests

```powershell
cd smart-canteen-food-waste-planner\backend
.\.venv\Scripts\pytest.exe tests\test_acceptance.py -v
```
