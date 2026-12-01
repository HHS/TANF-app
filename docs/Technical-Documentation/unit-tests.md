# TDP Tech Deep Dive - Automated Tests

For detailed layer ownership rules, core testing principles, and canonical mocking boilerplate across `pytest`, `go test`, `Jest`, and `Cypress`, see **[`docs/agents/testing.md`](../agents/testing.md)**.

## Backend Unit & Integration Tests (`pytest`)
* Uses `pytest`, `pytest-django`, `pytest-mock`, and `pytest-factoryboy`.
* Most tests are located in their relevant Django app under `tdrs-backend/tdpservice/**/test/`.
* Shared fixtures (including role-specific user fixtures and mocked ClamAV clients) are defined in `tdrs-backend/tdpservice/conftest.py`.
* Use `@pytest.mark.parametrize` (and `test.each` in Jest) where applicable to cover input/validation permutations without duplicating test boilerplate.
* Live Django-to-Go parser integration tests live under `tdrs-backend/tdpservice/parsers/test/integration/` and run against the `go-parser` container.
* Live ETL integration tests live under `tdrs-backend/tdpservice/etl/test/integration/`.

```bash
# Run standard backend pytest suite
task backend-pytest

# Run live Go parser integration suite
task backend-pytest-go-integration

# Run live ETL integration suite
task backend-pytest-etl-integration
```

## Go Parser Unit Tests (`go test`)
* Located in `tdrs-services/parser/internal/**`.
* Covers record decoding, field transformations, validation rules, and DB batch writing.

```bash
cd tdrs-services/parser && make test
```

## Frontend Unit & Component Tests (`Jest` + React Testing Library)
* Uses Jest and `@testing-library/react`.
* Tests exist alongside their associated action, component, hook, selector, or reducer under `tdrs-frontend/src/`.
* HTTP requests are mocked via `jest.mock('../../fetch-instance')` (`tdrs-frontend/src/__mocks__/fetch-instance.js`). Always reset mocks in `beforeEach` so call counts and queued responses do not leak between tests:

```javascript
import { get, post } from '../../fetch-instance'

jest.mock('../../fetch-instance')

describe('MyComponent', () => {
  beforeEach(() => {
    jest.clearAllMocks()
    // Re-seed default mock responses if needed (or use jest.resetAllMocks()
    // when tests override mockImplementation/mockReturnValue)
    get.mockResolvedValue({ data: [], error: null, status: 200, ok: true })
  })
})
```

```bash
# Run in Docker (watch-less)
task frontend-test

# Or locally in tdrs-frontend/
cd tdrs-frontend && yarn test
```

## Admin Console Unit Tests (`Vitest`)
* `tdrs-admin` unit tests use Vitest and run in Docker via Taskfile:

```bash
task admin-test
```

## Frontend Accessibility Tests (`Pa11y` & `cypress-axe`)
* `yarn test:accessibility` starts the app with `REACT_APP_PA11Y_TEST=true`, then runs `pa11y-ci` against the routes in `tdrs-frontend/.pa11yci.json`. The configuration specifies `WCAG2AA` (WCAG 2.0 AA), and screenshots are stored as CircleCI artifacts.
* `cypress-axe` (`tdrs-frontend/cypress/e2e/common-steps/a11y.js`) audits authenticated UI states during E2E runs.

```bash
cd tdrs-frontend && yarn test:accessibility
```

## End-to-End Integration Tests (`Cypress`)
* Uses Cypress with `@badeball/cypress-cucumber-preprocessor` (`tdrs-frontend/cypress/e2e/**/*.feature`).
* Synchronize on network calls using `cy.intercept(...).as('alias')` and `cy.wait('@alias')` rather than fixed `cy.wait(ms)` delays.
* See **[`cypress-integration-tests.md`](./cypress-integration-tests.md)** for setup and execution instructions, and **[`docs/agents/testing.md`](../agents/testing.md)** for what belongs in Cypress vs. Jest.

```bash
# Run locally via Taskfile
task frontend-e2e-local

# Or open Cypress interactively in tdrs-frontend/
cd tdrs-frontend && yarn test:e2e
```
