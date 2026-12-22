# Mounir Arayssi

I build backend applications, data pipelines, and machine learning models with Python and SQL. I work in live sports data operations at DraftKings and hold a B.S. in Computer Science from NC State.

[LinkedIn](https://www.linkedin.com/in/mounir-arayssi/) · [The Hoop Ledger](https://thehoopledger.com) · [Research and Writing](https://mounirarayssi.substack.com/)

## Technical Skills

| Area | Technologies |
|---|---|
| Languages | Python, SQL, JavaScript, Java |
| Backend & APIs | Django, FastAPI, REST APIs, SQLAlchemy |
| Data Engineering | PostgreSQL, MySQL, BigQuery, Airflow, ETL |
| Machine Learning | scikit-learn, CatBoost, LightGBM, SHAP |
| Analytics | pandas, NumPy, SciPy, Power BI, Excel |
| Development & Infrastructure | React, Docker, Git, GitHub Actions, Linux, GCP |

## Selected Projects

### [The Hoop Ledger](https://thehoopledger.com)

I built an independent forecasting platform that publishes predicted scores and win probabilities for every NBA game.

- **Data Engineering** — I built a Python pipeline that matches player IDs across public APIs and official injury reports. The 12-table PostgreSQL database covers nearly 7,000 games, 180,000 player box scores, and over 112,000 injury entries.
- **Modeling** — I trained gradient-boosted regressors on 21 pregame features, calibrated win probabilities from predicted margins, and used SHAP to explain what drove each forecast.
- **Evaluation** — I tested 187 additional play-by-play metrics using rolling 20-game windows. They helped explain how teams play but didn't improve winner accuracy on unseen games, so I kept them out of the model.

### American Food Supply

*Private commercial project · Django, PostgreSQL, openpyxl*

I worked with a wholesale exporter to bring order requests from WhatsApp, PDFs, and spreadsheets into one application. I built a nine-stage order workflow with role-based access, change history, and automated proforma invoices.

One challenge was catching catalog errors before they reached buyers. I built an Excel importer that previews changes and flags duplicate products, invalid UPCs, and corrupted prices. I tested it with 19,628 products in a development database.

## Basketball Research

I use Python and statistical analysis to study how NBA teams play and how they build their rosters.

- [Beyond the Five Positions](https://mounirarayssi.substack.com/p/beyond-the-five-positions-part-1) — I used roughly 80 features to classify 4,706 player-seasons into nine roles.
- [What Builds Champions?](https://mounirarayssi.substack.com/p/what-builds-champions) — I tested how more than 200 combinations of those roles related to team success across 390 team-seasons.
