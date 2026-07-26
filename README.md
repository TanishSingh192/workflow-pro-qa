# WorkFlow Pro — QA Automation Framework

Take-home case study solution: a runnable, multi-layer test automation
framework (API + Web UI + mobile) for the "WorkFlow Pro" B2B SaaS platform.

This is not a slideware answer — every test in this repository actually
executes and produces a real pass/fail report. Since no real WorkFlow Pro
backend exists to test against, the repo ships a small **mock application**
(`mock_app/`) that faithfully reproduces the behaviors described in the
brief (dynamic dashboard loading, optional 2FA, multi-tenant data isolation,
a REST API, a mobile-responsive layout). The framework code (page objects,
API client, fixtures, config) is written exactly as it would be against the
real product — swapping `TEST_ENV` to point at a real staging/production
deployment requires no test-code changes (see `docs/FRAMEWORK_DESIGN.md`).

## Repository layout

```
workflow-pro-qa/
├── mock_app/                  # Stand-in "system under test" (Flask)
│   ├── server.py
│   └── templates/
├── src/                       # The reusable framework
│   ├── config/                # Environment/config management
│   ├── pages/                 # Page Object Model
│   ├── api/                   # REST API client
│   └── utils/                 # Wait helpers, test-data factory
├── tests/
│   ├── conftest.py             # Shared fixtures (server lifecycle, auth, data)
│   ├── ui/                     # Browser-driven UI tests (Part 1)
│   ├── api/                    # API-layer tests (Part 3, API side)
│   └── integration/             # Cross-layer API+UI+mobile tests (Part 3)
├── test_data/                  # Seed users / tenants / projects (JSON)
├── docs/
│   ├── TEST_PLAN.md            # Overall test plan / scope / strategy
│   ├── FRAMEWORK_DESIGN.md     # Part 2: framework structure & design decisions
│   ├── TESTING_APPROACH.md     # Part 1 root-cause writeup + overall approach
│   └── original_flaky_repro/   # The original buggy script + proof of its bugs
├── reports/                    # Generated HTML test execution reports
├── .github/workflows/ci.yml    # CI/CD pipeline (multi-browser matrix + BrowserStack job)
├── pytest.ini
└── requirements.txt
```

## Prerequisites

- Python 3.11+
- pip

## Setup

```bash
git clone <this-repo-url>
cd workflow-pro-qa
python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate

pip install -r requirements.txt
playwright install --with-deps       # downloads Chromium/Firefox/WebKit
```

No database, Docker, or external account is required for local runs — the
mock app starts automatically inside the test session (see `tests/conftest.py`,
`mock_server` fixture) and is torn down when pytest exits.

## Running the tests

```bash
# Everything (API + UI + integration), Chromium by default
pytest

# Just the fast, browser-free API layer
pytest tests/api

# Just UI tests, in a specific browser
pytest tests/ui --browser firefox
pytest tests/ui --browser webkit

# The Part 3 API -> Web -> Mobile -> tenant-isolation flow
pytest tests/integration

# Generate a self-contained HTML report (also produced automatically in CI)
pytest --html=reports/full_test_report.html --self-contained-html

# Run in parallel across CPU cores
pytest -n auto

# Run only smoke-tagged tests (fast pre-merge subset)
pytest -m smoke
```

A pre-generated report from a real run is checked in at
`reports/full_test_report.html` — open it in any browser (21/21 passing).

### Running against a real environment instead of the mock app

```bash
TEST_ENV=staging pytest tests/api tests/ui
```

`TEST_ENV` selects a block in `src/config/environments.yaml` (`local`,
`staging`, `production`). Against anything other than `local`, the
`mock_server` fixture is skipped and tests hit the real base URLs/subdomains
defined there. No test file needs to change.

### Reproducing the original flaky test (for the write-up)

```bash
python docs/original_flaky_repro/run_slow_server.py &   # exaggerated latency, for demo purposes only
pytest docs/original_flaky_repro/original_test_repro.py
```

See `docs/TESTING_APPROACH.md` for the full analysis and the concrete
evidence gathered from running this.

## Documentation index

| Document | Covers |
|---|---|
| [`docs/TESTING_APPROACH.md`](docs/TESTING_APPROACH.md) | Part 1: flaky test root-cause analysis + fixes; overall testing philosophy; BrowserStack & CI strategy |
| [`docs/FRAMEWORK_DESIGN.md`](docs/FRAMEWORK_DESIGN.md) | Part 2: framework structure, configuration management, open questions/missing requirements |
| [`docs/TEST_PLAN.md`](docs/TEST_PLAN.md) | Scope, test types, environments, entry/exit criteria, risk-based prioritization |

## Assumptions made (see docs for full list)

- No real WorkFlow Pro instance exists, so a mock app stands in for it;
  all framework code is written to be environment-agnostic.
- Authentication is a simple bearer token issued by `/api/v1/auth/login`
  (production would use OAuth2/JWT with refresh tokens — noted in
  `FRAMEWORK_DESIGN.md`).
- 2FA uses a fixed demo code (`123456`) for deterministic testing.
- BrowserStack integration is represented via a swappable fixture
  (`mobile_page` in `tests/integration/test_project_creation_flow.py`) plus
  a manual/nightly CI job, since no BrowserStack account is available in
  this environment.
