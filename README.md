# Mounir Arayssi

I build backend applications, data pipelines, and machine learning models. I work in live sports data operations at DraftKings and hold a B.S. in Computer Science from NC State.

I'm based in Raleigh, NC, and open to relocation for full-time software engineering, data engineering, and analytics roles.

[LinkedIn](https://www.linkedin.com/in/mounir-arayssi/) · [The Hoop Ledger](https://thehoopledger.com) · [Research & Writing](https://mounirarayssi.substack.com/)

## Technical Skills

| Area | Technologies |
| --- | --- |
| Languages | Python, SQL, JavaScript, Java |
| Application Development | Django, FastAPI, React, REST APIs, SQLAlchemy |
| Data Engineering | PostgreSQL, MySQL, BigQuery, Apache Airflow, Google Cloud Storage |
| Machine Learning | scikit-learn, CatBoost, LightGBM, SHAP |
| Analytics & Reporting | pandas, NumPy, SciPy, Matplotlib, Power BI, Excel |
| Testing & Infrastructure | pytest, Git, GitHub Actions, Docker, Linux, NGINX |

## Selected Projects

### American Food Supply — B2B Operations Platform

*Private commercial project · Django, PostgreSQL, openpyxl, pytest*

I worked with a wholesale food exporter to bring order requests from WhatsApp, PDFs, and spreadsheets into a single application.

- **Order management** — Built a nine-stage workflow with account approvals, role-based access, change history, and automated proforma invoices.
- **Data validation** — Developed an Excel importer that previews changes and flags duplicate products, invalid UPCs, and corrupted prices. Loaded 19,628 products into a development database.
- **Testing** — Incorporated the owner's feedback across six development milestones and verified functionality with 706 passing automated tests.

### [The Hoop Ledger](https://thehoopledger.com) — NBA Forecasting Platform

*Independent project · Python, PostgreSQL, scikit-learn, SHAP, Astro, Cloudflare Pages*

I built The Hoop Ledger to publish score predictions and win probabilities for every NBA game and track how those forecasts perform over time.

- **Data engineering** — Automated API ingestion, injury report PDF parsing, player ID matching, and freshness checks. The 12-table PostgreSQL database covers nearly 7,000 games, 180,000 player box scores, and over 112,000 injury entries.
- **Machine learning** — Trained gradient-boosted regressors on 21 pregame features, including team strength, pace, rest, and player availability. Calibrated win probabilities from predicted margins and used SHAP to explain individual forecasts.
- **Evaluation** — Evaluated 5,608 forecasts, primarily through walk-forward backtesting. The model recorded a Brier score of 0.218 and predicted winners with 65.0% accuracy, compared with 65.4% for the Elo baseline.

I also tested 187 play-by-play metrics using rolling 20-game windows. They helped explain how teams play but didn't improve winner accuracy on unseen games, so I kept them out of the forecasting model.

## Research & Publications

### Are NBA Teams Becoming More Alike?

I tracked shot selection over 26 seasons and compared five dimensions of offensive style over 13 seasons. Teams grew more similar in where they shot, while differences in ball movement and who controlled the offense followed less consistent patterns.

[View code](https://github.com/MounirArayssi/NBA-Offensive-Identity)

### Beyond the Five Positions

I used roughly 80 features to classify 4,706 NBA player-seasons into nine roles based on how players contributed on the court.

[Read the article](https://mounirarayssi.substack.com/p/beyond-the-five-positions-part-1) · [View code](https://github.com/MounirArayssi/NBA-Player-Archetypes)

### What Builds Champions?

I tested how more than 200 combinations of player roles related to team success across 390 team-seasons and checked how sensitive the results were to changes in the analysis.

[Read the article](https://mounirarayssi.substack.com/p/what-builds-champions) · [View code](https://github.com/MounirArayssi/NBA-Player-Archetypes)
