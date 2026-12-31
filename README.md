# create-ynab-transaction

Install dependencies with [uv](https://docs.astral.sh/uv/):

```sh
uv sync
```

Run function locally:

```sh
uv run functions-framework --target process_request --debug
```

Test using curl:

```sh
curl localhost:8080 \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
        "amount":"$6.22",
        "name":"Key Food",
        "card":"Apple Card",
        "merchant":"Key Food",
        "date":"2025-08-09T21:26:45-04:00"
      }'
```

Add a dependency with `uv add <package>`. Cloud Functions deploys from `requirements.txt`, so regenerate it after any dependency change:

```sh
uv export --no-dev --no-hashes -o requirements.txt
```

Setup gcp auth:

```
gcloud auth application-default login
gcloud auth application-default set-quota-project <project-id>
```