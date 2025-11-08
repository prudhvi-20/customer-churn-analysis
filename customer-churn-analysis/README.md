# customer-churn-analysis

**Exploratory Data Analysis on Customer Churn** for a fictional SME client via *DataSolve Analytics UK*.

## Quickstart
```bash
# 1) (Optional) create & activate a virtual environment
python -m venv .venv && source .venv/bin/activate  # (Windows: .venv\Scripts\activate)

# 2) Install dependencies
pip install -r requirements.txt

# 3) Launch Jupyter in VS Code or browser
jupyter notebook
```

Open `churn_analysis.ipynb` and run the cells.

## Project Structure
```
customer-churn-analysis/
├── churn_analysis.ipynb
├── data/
│   └── churn_data.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Version Control (Essentials)
```bash
git init
git add .
git commit -m "Initial commit: project scaffold + sample analysis"
git branch -M main
git remote add origin https://github.com/<your-username>/customer-churn-analysis.git
git push -u origin main
```

## Assignment Notes
- Small sample dataset is included for quick testing.
- Replace `data/churn_data.csv` with your real dataset when ready.
- See the notebook for a simple profile, missing values check, and a churn rate plot.
