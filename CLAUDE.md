# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A single HTTP Cloud Function that receives a card purchase as JSON and posts it to YNAB as a transaction. All code is in `main.py`; the entry point is `process_request`.

## Commands

```sh
uv sync                                                        # install dependencies
uv run functions-framework --target process_request --debug    # serve on localhost:8080
uv add <package>                                               # add a dependency
uv export --no-dev --no-hashes -o requirements.txt             # required after any dependency change
uv run pytest path/to/test_file.py::test_name                  # single test
```

Cloud Functions deploys from `requirements.txt`, not `uv.lock`, so the two must stay in sync.

pytest is a dev dependency, but the repo has no tests yet and no linter config (the devcontainer only installs the Ruff VS Code extension).

A sample request for the local server is in `README.md`. A successful request creates a real transaction in the YNAB budget.

GCP auth, needed to run locally:

```sh
gcloud auth application-default login
gcloud auth application-default set-quota-project <project-id>
```

## Configuration

All YNAB settings come from one JSON blob:

```json
{
  "access_token": "...",
  "budget_id": "...",
  "accounts": [{"name": "<card name>", "id": "<ynab account id>"}],
  "merchants": [{"name": "<merchant>", "category_id": "<ynab category id>"}]
}
```

It is read from the `YNAB_SECRETS` env var, falling back to the `ynab` secret in Google Secret Manager under `GCP_PROJECT_ID`. `.env` is loaded automatically.

- The secret is loaded at import time, and `get_secret` is called even when `YNAB_SECRETS` is set (it is the eagerly evaluated default of `os.environ.get`). Importing `main`, including from a test, therefore needs GCP credentials or a mocked `SecretManagerServiceClient`.
- `ynab_secrets.json`, `accounts.json`, `merchants.json` and `categories.txt` are gitignored local reference data. The code does not read them.

## Request handling

- Card and merchant names are matched exactly. An unknown card returns 400. An unknown merchant still posts, without a category, and the response says it needs categorizing.
- The merchant is also used as the payee. The request's `name` field is accepted but unused.
- Amounts are converted to YNAB milliunits (×1000) and negated so purchases register as outflows.
- Only the date portion of the incoming ISO timestamp is kept, so no timezone conversion happens.
