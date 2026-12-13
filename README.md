# SimpliShop

## Problem

SimpliShop is a coursework storefront that explores how to deploy a browser-based shopping flow and persist accounts on Azure. The [YouTube demo](https://youtu.be/8Vg4l9rGtW8) shows the submitted project. The [cost estimate](report/cost-estimate.md) models the configuration at about **US$31.18 per month** using the Azure Pricing Calculator at the time of submission.

## Architecture & Stack

Azure App Service hosts a Python 3.11 FastAPI app that serves HTML, CSS, and JavaScript alongside the account API. The API connects to Azure SQL through `pyodbc` and Microsoft ODBC Driver 18. The [GitHub Actions workflow](.github/workflows/main_simplishop-system.yml) builds and deploys the app on pushes to `main`.

## Key Features

- Browse and search the catalog with suggestions, then compare products side by side.
- Keep cart state in browser session storage and walk through shipping, simulated payment, and confirmation.
- Create an account and sign in through `/api/signup` and `/api/login` with a configured database. `/health` reports database connectivity.

![SimpliShop architecture diagram](diagram/architecture.png)

## Deployment Evidence

| Azure resource overview | GitHub Actions deployment |
| --- | --- |
| ![Azure Portal overview for SimpliShop](deployment/screenshots/Deliverable%202%20-%20Deployment%20Documentation%20-%20Method%20B%20%28GUI%29/Overview_SimpliShop.png) | ![GitHub Actions build and deployment for SimpliShop](deployment/screenshots/Deliverable%202%20-%20Deployment%20Documentation%20-%20Method%20B%20%28GUI%29/CICD_SimpliShop.png) |

See the [Azure deployment walkthrough](deployment/README.md) and [deployment screenshots](deployment/screenshots/). [Azure endpoint from the original submission](https://simplishop-system-e5gedhdsbacjbmcn.southeastasia-01.azurewebsites.net) (current availability unverified).

## Getting Started

From the cloned repository root, set up a Python 3.11 virtual environment. These commands use PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

For signup and login, install Microsoft ODBC Driver 18 for SQL Server and set `DB_SERVER`, `DB_NAME`, `DB_USER`, and `DB_PASS` in the shell with values for a disposable database. `DB_DRIVER` defaults to `{ODBC Driver 18 for SQL Server}`. The coursework app stores account passwords as plaintext, so use throwaway credentials when testing. Start FastAPI from the repository root so it can find the storefront files.

```powershell
.\.venv\Scripts\python.exe -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Open [the storefront](http://127.0.0.1:8000/) or [the health endpoint](http://127.0.0.1:8000/health). With an unreachable database, startup logs a connection failure and the health endpoint reports a degraded status. External CDN assets require an internet connection.

## Coursework, Credits & Validation

Carl Renz M. Colico and Francis Gabriel Nonato built SimpliShop for CSEC 3 (Cloud Computing), BSCS 3-A. See the [changelog](CHANGELOG.md) for recorded contributions.

The portfolio copy was prepared from `SimpliShop-main.zip`. The source and deployment material were preserved, and the audit compared the archive with the earlier GitHub version after line-ending normalization. See [validation](VALIDATION.md), [file inventory](FILES.md), and [data and publishing notes](DATA.md). Original notices apply to collaborative work and third-party assets.
