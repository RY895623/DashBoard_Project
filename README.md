# 📊 Advanced Data Dashboard

A multi-page interactive data analytics dashboard built with **Streamlit**. Upload any CSV dataset and instantly get data previews, dynamic visualizations, and ML-powered predictions — no coding required.

LIVE LINK : https://huggingface.co/spaces/RY894523/data-dashboard

---

## 🚀 Features

- 📋 **Data Overview** — Instant preview and statistical summary of your uploaded dataset
- 📈 **Dynamic Analysis** — Interactive charts with flexible axis, chart type, color, and filter controls
- 🔮 **Smart Prediction** — Train a Random Forest model on your data and make live predictions
- 🗂️ **Multi-Page Layout** — Clean sidebar navigation across 3 dedicated pages
- 🎛️ **Auto Column Detection** — Automatically detects numeric, categorical, and date columns
- 📅 **Date Feature Engineering** — Date columns are auto-expanded into year, month, day, weekday features

---

## 🗃️ Project Structure

```
DashBoard_Project/
│
├── app.py                  # Main entry point & homepage
├── utils.py                # Shared utility (CSV loader with date parsing)
├── requirements.txt        # Python dependencies
├── data.csv                # Sample sales dataset
│
└── pages/
    ├── 1_overview.py       # Page 1 — Data preview & statistics
    ├── 2_Analysis.py       # Page 2 — Dynamic charts & KPIs
    └── 3_Prediction.py     # Page 3 — ML prediction system
```

---

## 📄 Pages

### 📋 Page 1 — Overview (`1_overview.py`)
Upload your CSV and get an instant snapshot of your data:
- **Data Preview** — Shows the first few rows of your dataset using `st.dataframe`
- **Stats Summary** — Displays count, mean, std, min, max for all numeric columns via `df.describe()`

---

### 📈 Page 2 — Dynamic Analysis (`2_Analysis.py`)
A fully interactive data exploration page:
- **Auto-detects** numeric, categorical, and date columns from your CSV
- **Sidebar Controls** — Choose X-axis, Y-axis, chart type (Bar, Line, Scatter, Pie), and an optional color grouping
- **Dynamic Filters** — Multi-select filters auto-generated for every categorical column
- **KPI Cards** — Automatically shows sum metrics for up to 3 numeric columns
- **Plotly Charts** — All visualizations are interactive and rendered with Plotly Express

---

### 🔮 Page 3 — Smart Prediction (`3_Prediction.py`)
An end-to-end machine learning prediction system:
- **Target Selection** — Pick any numeric column as the prediction target
- **Feature Selection** — Choose which columns to use as model inputs
- **Auto Preprocessing** — Categorical columns are label-encoded; date columns are split into year/month/day/weekday features; datetime types are safely excluded
- **Model** — Trains a `RandomForestRegressor` (scikit-learn) on your data
- **Live Prediction** — Enter custom input values and click **Predict** to get an instant result
- **Safety Checks** — Handles missing numerics, invalid targets, and broken features gracefully with clear error messages

---

## 📦 Installation

**1. Clone the repository**
```bash
git clone https://github.com/your-username/DashBoard_Project.git
cd DashBoard_Project
```

**2. Create and activate a virtual environment**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

---

## ▶️ Running the App

```bash
streamlit run app.py
```

Open your browser at `http://localhost:8501` and use the sidebar to navigate pages.

---

## 📊 Sample Dataset (`data.csv`)

| Column     | Type     | Description                               |
|------------|----------|-------------------------------------------|
| `date`     | datetime | Date of the transaction                   |
| `region`   | string   | Geographic region (North/South/East/West) |
| `category` | string   | Product category                          |
| `sales`    | float    | Sales amount                              |
| `profit`   | float    | Profit amount                             |

You can replace this with any CSV file — the dashboard auto-adapts to your columns.

---

## 🛠️ Tech Stack

| Library        | Purpose                           |
|----------------|-----------------------------------|
| `streamlit`    | Web app framework & multi-page UI |
| `pandas`       | Data loading & manipulation       |
| `plotly`       | Interactive charts                |
| `scikit-learn` | Random Forest ML model            |
| `matplotlib`   | Static visualizations             |
| `shap`         | Model explainability              |
| `reportlab`    | PDF report generation             |

---

## 📋 Requirements

- Python 3.8+
- All dependencies listed in `requirements.txt`

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
