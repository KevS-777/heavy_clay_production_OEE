# Heavy Clay Manufacturing Database Project

This project builds a MySQL database for analyzing daily Overall Equipment Effectiveness (OEE) and event-level downtime in a heavy clay manufacturing line, before and after a Lean Six Sigma (LSS) intervention.

## Data and Project files

- Dataset download: [[dataset link](https://zenodo.org/records/17855209)]
- `DSCI 551 - Final Report.pdf` - This is final report submission. 
- `src/ETL.ipynb` — data cleaning, transformation, loading, queries, and index experiments
- `data/raw/` — original source CSV files
- `data/clean/` — cleaned CSV files
- `data/finalized/` — CSV files of normalized tables

## Running the project

1. Install the required Python packages used by the notebook (pandas, SQLAlchemy, and `mysql-connector-python`).
2. Install and start MySQL.
3. Open `src/ETL.ipynb` in Jupyter. 
5. Update the connection settings for your local MySQL server when prompted.
6. Run the notebook cells in order to create the database, load the finalized CSVs, run the query workload, and perform the index experiments.

You may run ETL.ipynb once fully through. Subsequent runs should not run the insert data section multiple times or it will insert duplicate data. Queries like workload, EXPLAIN, EXPLAIN analyze and other ETL pipeline aspects are good to re-run.

## Database schema

The MySQL database contains four tables:

- `program_initiative` — intervention program and observation period
- `stop_category` — unique stop-group and stop-reason combinations
- `oee_production_day` — daily production measures and OEE components
- `downtime_event` — event-level downtime details and foreign keys to related tables

The data contains 2 initiatives, 25 stop categories, 105 production-day records, and 1,175 downtime events.

## Index experiment

Five composite index designs on `downtime_event` were compared. Candidate D, `(initiative_id, stop_type, event_date, stop_duration_min)`, had the best recorded result for the top-ten downtime query in this experiment. 
