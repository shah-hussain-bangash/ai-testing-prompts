# NAWA test setup

[Project inventory](README.md)

Use the setup for the source you are testing. The individual check pages list their commands and any extra prerequisites.

## Public Python demo

Install Python 3.11 or 3.12 and the PDF requirements from the repository root. The OCR tests also need Tesseract on `PATH` with English data. The Linux CI job installs both English and Arabic data.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r demo/requirements-pdf.txt
cd demo
python -m unittest discover -s tests -v
```

For the PostgreSQL suite, use a disposable PostgreSQL 17 database with a role allowed to create and drop its own test schema. Install `psycopg[binary]>=3.2,<4`, set `NAWA_TEST_POSTGRES=1` and provide `POSTGRES_HOST`, `POSTGRES_DB`, `POSTGRES_USER` and `POSTGRES_PASSWORD` through the environment. [Demo and database CI setup](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/.github/workflows/demo-tests.yml)

## Portal pytest and build checks

From the portal root, use Python 3.12 or 3.13 and Node 22.12+ within major 22, or Node 24, with npm 10+. Use an isolated checkout and a clean environment.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --require-hashes -r requirements-dev.lock
export PYTHONPATH=backend/src
python -m pytest -q -rs
```

On Windows activate `.venv\Scripts\Activate.ps1` and set `$env:PYTHONPATH = 'backend/src'`. The pytest config collects `tests/integration` by default. Keep the environment variable for subprocesses such as the document-worker check. The fresh-database fixtures use temporary SQLite and synthetic identities. For real OCR checks install Poppler and Tesseract with `eng` and `ara` on `PATH`. For the native Windows job-object check, run on Windows. [Pytest configuration](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/pyproject.toml) · [Application checks workflow](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/.github/workflows/ci.yml)

## Portal browser journeys

Use a separate portal directory with a fresh test database and synthetic data. Configure the isolated `.env` with `APP_ENV=test`, `AUTH_MODE=demo`, `SEED_DEMO=true`, `DATABASE_URL=sqlite:///./.data/browser-test.db`, `DATA_DIR=.data/browser-test` and the extractive model. Run `python nawa.py setup --browser` and `python nawa.py run --api-port 8001 --web-port 5173` in that directory. The launcher starts the worker. In a second terminal, activate the portal virtual environment and set `WEB_TEST_URL=http://localhost:5173` (PowerShell: `$env:WEB_TEST_URL = 'http://localhost:5173'`). Install Playwright Chromium system libraries on Linux if needed. Scripts that accept `PLAYWRIGHT_CHROMIUM_EXECUTABLE` can use a separately installed Chromium. Use synthetic files and accounts throughout. Some older journeys accept an arbitrary origin, so confirm the URL before starting them. The newer write-capable journeys check for a loopback test-mode portal.

## Portal JavaScript browser audits

Start the isolated portal using the [browser journey setup](#portal-browser-journeys). Use the running isolated demo portal, Chrome, Node and a separate install of Playwright and axe-core. These audit packages are resolved through `NODE_PATH`, outside the portal’s frontend install.

```powershell
$auditDependencies = Join-Path $env:TEMP "nawa-browser-audit"
npm install --prefix $auditDependencies --no-save --ignore-scripts playwright@1.62.0 axe-core@4.11.1
$env:NODE_PATH = Join-Path $auditDependencies "node_modules"
$env:NAWA_AUDIT_URL = "http://localhost:5173/"
```

Set `NAWA_CHROME` to the executable path if the Windows Chrome default does not apply. For alternate engines install `firefox webkit` using the Playwright CLI in `$env:NODE_PATH/playwright/cli.js`, then set `NAWA_AUDIT_BROWSER` to `firefox` or `webkit` and rerun the dashboard accessibility script. For the Chromium forced-colors check set `NAWA_AUDIT_BROWSER=chromium` and add `--forced-colors` after the output file. The audit reports target selected widths and browser states.

## Portal operational rehearsals

Use the portal environment from the [pytest setup](#portal-pytest-and-build-checks). Run each rehearsal command from the portal root unless its page specifies another directory. Use only synthetic inputs, loopback services and disposable databases for write-capable checks.
