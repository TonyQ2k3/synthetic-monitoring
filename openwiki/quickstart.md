# Synthetic Monitoring Server Documentation

## Overview

This repository contains an ExpressJS-based synthetic monitoring server that automates browserantlr tests using Cypress. The system runs tests at scheduled intervals and provides a REST API for result retrieval.

## Quickstart

1. **Installation**
   ```bash
   npm install
   npm start
   ```

2. **Configuration**
   - Create `.env` file at the root:
     ```
     CRON_SCHEDULE=*/1 * * * *
     MONGO_URI=mongodb://<username>:<password>@<host>:<port>/<database>
     ```

3. **Add Tests**
   - Place Cypress tests in `cypress/e2e/`
   - Follow Cypress integration test guidelines as per Cypress docs.

4. **API Endpoints**
   - `GET /` – Returns current test summary (latest results)
   - `POST /create` – Creates new test file via `src/controllers/testController.js`:
    1. Generates unique filename using timestamp
    2. Writes received JavaScript test code to `cypress/e2e/`
    3. Returns confirmation message with test name

Test files are structured using MongoDB schema from `src/models/reportModel.js` and processed by `utils/testResultFormatter.js`.

## Key Components

- **Architecture**: ExpressJS server with Mongo entendre as backend.
- **Testing**: Cypress for browser/ e2e tests.
- **Scheduling**: Node-cron schedules periodic test runs.
- **Reporting**: Test results are serialized to MongoDB and exposed via REST API.

## Development Workflow

1. Edit tests in `cypress/e2e/`
2. Changes auto‑run via_hostname Cron, or manually via `/create` endpoint.
3. Results are stored in MongoDB and exposed via API.

## Next Steps

For detailed explanations of specific components, follow these links:
- [Architecture Overview](architecture/overview.md)
- [Testing Strategy](testing/cypress.md)
- [Database Schema](database/schema.md)
- [API Reference](api/endpoints.md)

*Generated from codebase analysis*