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

- **ExpressJS Server** (`index.js`): Handles API routes and scheduling
- **Test Controller** (`src/controllers/testController.js`): Manages test file creation via `/create` endpoint
- **Cypress**: Runs the e2e test suites scheduled by `node-cron`.
- **MongoDB Model** (`src/models/reportModel.js`): Stores test reports with detailed schema
- **Result Formatter** (`utils/testResultFormatter.js`): Converts raw Cypress output to structured reports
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