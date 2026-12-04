# STAC Collection Discovery API

![](./assets/logo.svg)

A collection-search-only STAC API that aggregates collection search results from multiple upstream STAC APIs. This API provides collection discovery functionality only - it does not support item search operations.

## Features

- Combines collection search results from multiple upstream STAC APIs
- Supports standard STAC collection search parameters (bbox, datetime, limit, fields, sortby, filter, free text)
- Token-based pagination across multiple APIs
- Health check endpoint for monitoring upstream API availability and collection-search capability
- Graceful handling of upstream API failures with the `strict` query parameter. When `strict=false` (default), failed upstream APIs are skipped and their URLs are returned in the `X-Failed-Upstream-Apis` response header. The response body includes `upstreamErrors`, keyed by those same URLs, with an HTTP `status` (or `null` for request failures) and a short `message` from the upstream JSON error when available. When `strict=true`, the search fails fast if any upstream API errors.

## Running it locally

### Run the server with uvicorn

Set the required environment variable with comma-separated STAC API URLs:

```bash
export UPSTREAM_API_URLS=https://stac.eoapi.dev,https://stac.maap-project.org
```

Run the server:

```bash
uv run python -m uvicorn stac_fastapi.collection_discovery.app:app \
  --host 0.0.0.0 \
  --port 8000 \
  --reload
```

### Run the server with Docker

Run the docker network (STAC Collection Discovery API + STAC Browser)

```bash
docker compose up
```

This will bring the API up at `http://localhost:8000` and a STAC Browser instance at `http://localhost:8080`.
