# Architecture Overview

## System Components

```
Cron Scheduler ────┐
                    ▼
              Cypress Runner ──► Result Formatter ──► MongoDB
                    │                                      │
                    └──► CURRENT_SUMMARY (in‑memory) ◄─────┘
                                                        │
                                              Express API (GET /)
```

## Key Components

- **ExpressJS Server** (`index.js`): Handles HTTP requests, serves results, and wires up middleware (`helmet`, `cors`, `express.json/text/raw`).
- **MongoDB** (`mongoose`): Stores test reports via the `Report` model (`src/models/reportModel.js`).
- **Cypress**: Runs the e2e test suites scheduled by `node-cron`.
- **Result Formatter** (`utils/testResultFormatter.js`): Transforms raw Cypress output into a normalized structure for storage and API response.
- **Cron Scheduler**: Executes `runTestSuites()` at the interval defined in `CRON_SCHEDULE`.

## Data Flow

1. `node-cron` triggers `runTestSuites()` → calls `runCypress()`.
2. `cypress.run()` returns raw results.
3. On success, `monitorReportStatus()` formats the results and updates `CURRENT_SUMMARY`.
4. Each run is persisted via `saveReportToDB()` (implemented in `index.js`).
5. `GET /` returns the latest `CURRENT_SUMMARY`.

## Configuration

| Variable | Purpose |
|----------|---------|
| `CRON_SCHEDULE` | Cron expression for test frequency |
| `MONGO_URI` | MongoDB connection string |

 See `README.md` for setup instructions.