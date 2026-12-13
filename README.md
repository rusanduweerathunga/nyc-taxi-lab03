# NIBM Data Engineering — Lab 03 starter (classroom revision)

Lecture 04: incremental ingestion and change capture. Follow the separate LMS PDF.
Previous Lab 02 dbt models are supplied complete. Use a fresh `nyc_taxi_lab03` database.

All data are bundled synthetic CSV fixtures in `data/samples/` (three months, a zone lookup,
and corrected January). No TLC download or archive backfill is needed. `setup` copies
missing files into the ignored `data/raw/` cache and loads reference zones. `stage-correction`
replaces only the working January file. `restore-samples` restores working files but does
not change the database; use a fresh dedicated database for a complete replay.

From the root, copy `.env.example` to `.env`, configure credentials, create the database,
run `uv sync --project etl`, `uv sync --project dbt`, then:

```
uv run --project etl python etl/cli.py setup
```

Implement four TODOs using the PDF: decision policy, atomic write, bounded range loop,
CDC applier. Run `uv run --project etl python -m unittest discover -s tests -p "test_*.py"`.
The untouched starter deliberately fails four policy tests and the new pipeline TODOs.
The final expected sample totals after correction are 6 trips and 103.00 in fares.

Clear inherited DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD before dbt; run
`dbt debug` with the root `.env` and verify the connection fields before `dbt build`.
For CDC, run `sql/cdc_demo/setup.sql`, then `reset.sql` before seeding. Customer IDs
are immutable. The demo assumes sequential source transactions and one consumer.

Track bundled synthetic fixtures and code; never commit the working cache, credentials,
virtual environments, or LMS materials. Dependency installation may require internet;
the lab data path does not. The separate optional integration script needs a fresh
`nyc_taxi_lab03_test` database. No real TLC data or full historical archive is required.


## Lab 03 results – Rusandu Dulwan Weerathunga

### Implementation
- TODO 1 (etl/policy.py): choose_action returns LOAD / SKIP / REPLACE using the checksum.
- TODO 2 (etl/pipeline.py): apply_month deletes the month, COPYs rows, checks the count and writes the ledger in one transaction.
- TODO 3 (etl/pipeline.py): run_range loads each month in the range, committing each separately.
- TODO 4 (sql/cdc_demo/apply.sql): applies CDC events in order with a locked checkpoint, committed atomically.

### Verified results
- Unit tests: 9 passed.
- January first load LOAD (4 source rows, 3 accepted); rerun SKIP.
- Backfill 2024-01 to 2024-03 loaded all three months; second run all SKIP (7 trips / 130.00).
- Simulated failure after DELETE rolled back: data kept at 7 / 130.00, failure recorded in meta.ingestion_failures.
- Corrected January retry: REPLACE; final 6 trips / 103.00; rerun SKIP.
- dbt debug connected to nyc_taxi_lab03; dbt build PASS=17 ERROR=0; fct_trips and daily_taxi_report = 6 / 103.00.
- CDC: rollback left target unchanged; apply and replay gave 101 Colombo, 102 Matara, 104 Negombo; source/target EXCEPT check returned 0 rows.

### Reflection
1. A checksum only detects a changed file; the write must be transactional so a crash cannot lose or duplicate rows.
2. Timestamp windows miss rows committed late with older timestamps, and deleted rows cannot be selected.
3. If the ledger and data are not committed together, the pipeline may wrongly SKIP or load duplicates.
4. In production, use log-based CDC (PostgreSQL logical decoding / Debezium) ordered by commit LSN.